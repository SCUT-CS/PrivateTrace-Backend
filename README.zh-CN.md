# PrivateTrace-Backend

[English](README.md)

服务器需要打开多少份轨迹文件，才能判断哪些人可能在同一时段内接近？这个 Spring Boot 原型先用 B+ 树筛选时间区间，再读取候选密文轨迹，交给 PrivateTrace 进行空间比较。项目源自 2023 年攀登计划，包含百度地图演示界面。

![Web interface · 系统界面](img/4.png)

## 四次请求如何完成一次查询

```mermaid
sequenceDiagram
    participant UI as Browser
    participant API as doController
    participant DB as BTreePlus / TreeUtils
    participant Core as CCircleTree
    UI->>API: POST /priloc/upload/{userId}
    API-->>UI: Trajectory
    UI->>API: GET /priloc/encrypt/{userId}
    API-->>UI: EncTrajectory
    UI->>API: /priloc/query/{userId}
    API->>DB: Find overlapping intervals
    DB-->>API: Candidate paths and encrypted trajectories
    API->>Core: Compare candidates
    Core-->>API: Query result
    API-->>UI: Boolean
    UI->>API: GET /priloc/check/{userId}
    API-->>UI: Trajectories for review
```

[控制器](PriTLD/src/main/java/cn/edu/scut/priloc/web/controller/doController.java) 依赖 HTTP 会话，四步需保持相同的会话 Cookie 和 `userId`。上传接口接收 multipart 文件，并将 WGS84 坐标转成 BD-09 用于地图展示。查询时取走会话中的密文并保存候选路径。检查时取走明文轨迹和候选列表。重复完整查询需从上传开始。

## 为什么需要向前回溯

假设查询区间为 10:00 到 10:20。一条 09:50 开始、10:05 结束的轨迹与它重叠了五分钟。只查 10:00 之后开始的轨迹会漏掉它。[BTreePlus.find](PriTLD/src/main/java/cn/edu/scut/priloc/mapper/BTreePlus.java) 记录库中最长轨迹时长 `L`，从 `queryStart − L` 开始沿叶节点扫描，按下列条件筛选。

```text
queryStart - L <= candidateStart < queryEnd
candidateEnd > queryStart
candidateUserId != queryUserId
```

| 候选轨迹 | 处理 | 原因 |
| --- | --- | --- |
| 09:50–10:05 | 保留 | 提前开始，存在交集 |
| 09:50–10:00 | 跳过 | 仅在起点接触 |
| 10:15–10:30 | 保留 | 跨过查询终点 |
| 10:20–10:30 | 跳过 | 仅在终点接触 |

表中假设用户不同。最长时长越大，扫描范围就越宽。保留下来的轨迹还需要进行空间判断。[索引结构](img/1.png) · [区间交集](img/2.png) · [系统架构](img/5.png)

## 本地环境与版本兼容性

1. 使用 JDK 17、Maven 和兼容的 `cn.edu.scut:PriLoc:1.0`。[后端服务](PriTLD/src/main/java/cn/edu/scut/priloc/service/impl/EncTrajectoryServiceImpl.java) 需要 `CCircleTree.run()` 返回布尔值，[公开 Java 核心](https://github.com/liukanshan1/PrivateTrace-Core/blob/main/src/main/java/Priloc/protocol/CCircleTree.java) 则声明为 `void run()`，同时缺少 `sg.smu.securecom`。联合构建前需要解决这两处问题。
2. 在 [application.yml](PriTLD/src/main/resources/application.yml) 中调整 Tomcat 和当前 `fzy` 配置的 Windows 路径。`tree.db-path`、`tree.data-path`、`tree.temp-path` 分别指向密文库、明文库和上传临时目录。[TreeUtils](PriTLD/src/main/java/cn/edu/scut/priloc/util/TreeUtils.java) 需要序列化的 `tree.txt` 和配套数据文件。准备独立测试库时可参考[建库程序](PriTLD/src/main/java/cn/edu/scut/priloc/createDataBase.java)。
3. 满足上述条件后，在根目录运行 `mvn -f PriTLD/pom.xml spring-boot:run`，访问 `http://localhost:8080/`。百度地图配置见[静态前端](PriTLD/src/main/resources/static/)。`GET /priloc/showAll` 可查看索引记录。查询返回真时，控制器可能向测试库写入新记录。
