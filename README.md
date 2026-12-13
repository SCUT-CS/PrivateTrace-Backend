# PrivateTrace-Backend

[简体中文](README.zh-CN.md)

Spring Boot web prototype for privacy-preserving contact tracing, developed as part of a 2023 Pandeng Program project. It combines trajectory upload and query endpoints with a browser-based Baidu Maps demo.

![PrivateTrace web interface](img/4.png)

## How it works

A custom B+ tree indexes trajectory start times and narrows queries to candidates whose time spans overlap. That filtering step reduces the input to encrypted spatial comparisons. See the [index implementation](PriTLD/src/main/java/cn/edu/scut/priloc/mapper/) and the [trajectory service](PriTLD/src/main/java/cn/edu/scut/priloc/service/). The controller under `/priloc` exposes demo operations for viewing, uploading, encrypting, querying, and checking trajectories.

![System architecture](img/5.png)

## Run locally

Use JDK 17 and Maven. The backend depends on the `cn.edu.scut:PriLoc:1.0` artifact, so clone the [Java core](https://github.com/liukanshan1/PrivateTrace-Core) and install it into your local Maven repository first. Building that artifact from source also requires the Java core's `sg.smu.securecom` dependency, which the public checkout does not include.

```sh
# In the PrivateTrace-Core checkout
mvn install

# From the PrivateTrace-Backend root
mvn -f PriTLD/pom.xml spring-boot:run
```

Open `http://localhost:8080/`. The [static frontend](PriTLD/src/main/resources/static/) includes the map demo. Use your own Baidu Maps API configuration if the map does not render. The [controller](PriTLD/src/main/java/cn/edu/scut/priloc/web/controller/doController.java) and dataset utilities in [the application package](PriTLD/src/main/java/cn/edu/scut/priloc/) show the expected test data and routes. Use sample trajectories for local experiments.
