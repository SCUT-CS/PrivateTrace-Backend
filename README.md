# PrivateTrace-Backend

[简体中文](README.zh-CN.md)

This Spring Boot prototype asks a systems question: how many trajectory files must a server open before it can test for proximity? A B+ tree filters by time, then the service loads encrypted candidates and delegates spatial comparisons to PrivateTrace. The 2023 Pandeng Program project includes a Baidu Maps interface.

![Web interface · 系统界面](img/4.png)

## One query across four requests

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

The [controller](PriTLD/src/main/java/cn/edu/scut/priloc/web/controller/doController.java) uses HTTP session state. Keep the same session cookie and `userId` throughout. Upload accepts a multipart file and converts coordinates from WGS84 to BD-09 for display. Query consumes the encrypted session entry and saves candidate paths. Check consumes the plaintext entry and candidate list. To repeat a full query, start again with upload.

## Why the scan starts before the query

Suppose the query runs from 10:00 to 10:20. A trajectory that starts at 09:50 and ends at 10:05 overlaps for five minutes. Searching only for starts after 10:00 would miss it. [BTreePlus.find](PriTLD/src/main/java/cn/edu/scut/priloc/mapper/BTreePlus.java) tracks the longest stored duration `L` and starts the search at `queryStart − L`. It walks linked leaves and applies these conditions.

```text
queryStart - L <= candidateStart < queryEnd
candidateEnd > queryStart
candidateUserId != queryUserId
```

| Candidate | Outcome | Reason |
| --- | --- | --- |
| 09:50–10:05 | Keep | Starts earlier but overlaps |
| 09:50–10:00 | Skip | Only touches the start |
| 10:15–10:30 | Keep | Extends past the query |
| 10:20–10:30 | Skip | Only touches the end |

The table assumes different users. A longer maximum duration broadens the scan. The service still has to test spatial proximity for every retained candidate. [Index diagram](img/1.png) · [Overlap cases](img/2.png) · [System architecture](img/5.png)

## Local setup and compatibility

1. Use JDK 17, Maven and a compatible `cn.edu.scut:PriLoc:1.0` artifact. The [service](PriTLD/src/main/java/cn/edu/scut/priloc/service/impl/EncTrajectoryServiceImpl.java) expects a Boolean result from `CCircleTree.run()`. The [public Java core](https://github.com/liukanshan1/PrivateTrace-Core/blob/main/src/main/java/Priloc/protocol/CCircleTree.java) declares `void run()` and also needs `sg.smu.securecom`. Resolve both issues before building the pair.
2. In [application.yml](PriTLD/src/main/resources/application.yml), replace the Windows paths for Tomcat and the active `fzy` profile. Set `tree.db-path`, `tree.data-path` and `tree.temp-path` for encrypted data, plaintext data and uploads. [TreeUtils](PriTLD/src/main/java/cn/edu/scut/priloc/util/TreeUtils.java) expects a serialized `tree.txt` with matching files. Review [the database builder](PriTLD/src/main/java/cn/edu/scut/priloc/createDataBase.java) before preparing a disposable test dataset.
3. Once those prerequisites are met, run `mvn -f PriTLD/pom.xml spring-boot:run` and visit `http://localhost:8080/`. Configure Baidu Maps in the [static frontend](PriTLD/src/main/resources/static/). `GET /priloc/showAll` lists index entries. A positive query can add a record to the test database.
