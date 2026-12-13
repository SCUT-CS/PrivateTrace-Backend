# PrivateTrace-Backend

[English](README.md)

用于隐私保护接触追溯的 Spring Boot Web 原型，源自 2023 年攀登计划项目。系统提供轨迹上传、查询接口和基于百度地图的网页演示。

![PrivateTrace 系统界面](img/4.png)

## 工作流程

自定义 B+ 树以轨迹开始时间作为索引，先筛选时间区间有交集的候选轨迹，再执行密文空间比较。相关实现见 [索引代码](PriTLD/src/main/java/cn/edu/scut/priloc/mapper/)与[轨迹服务](PriTLD/src/main/java/cn/edu/scut/priloc/service/)。`/priloc` 下的控制器提供轨迹查看、上传、加密、查询与结果检查接口。

![系统架构](img/5.png)

## 本地运行

使用 JDK 17 和 Maven。后端依赖 `cn.edu.scut:PriLoc:1.0`，请先克隆 [Java 核心仓库](https://github.com/liukanshan1/PrivateTrace-Core)，并将其安装到本地 Maven 仓库。从源码构建核心包还需要 `sg.smu.securecom`，目前公开仓库缺少该依赖。

```sh
# 在 PrivateTrace-Core 根目录运行
mvn install

# 在 PrivateTrace-Backend 根目录运行
mvn -f PriTLD/pom.xml spring-boot:run
```

打开 `http://localhost:8080/`。[静态前端](PriTLD/src/main/resources/static/)包含地图演示。如果地图无法加载，请使用自己的百度地图 API 配置。[控制器](PriTLD/src/main/java/cn/edu/scut/priloc/web/controller/doController.java)和[应用源码](PriTLD/src/main/java/cn/edu/scut/priloc/)中的数据工具可用于核对路由和测试数据格式。本地实验请使用样例轨迹。
