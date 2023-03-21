# 老寇云平台架构演变之路

### 架构演变之路1-架构图（Apollo+Eureka）
![image](https://user-images.githubusercontent.com/48756217/224471205-6a43d775-de3d-4ae3-8541-242b620d9941.png)
#### Eureka已停止维护，宣布闭源啦，需要切换注册中心，而且Apollo使用较复杂，部署运维不方便（个人观点，不喜勿喷）

### 架构演变之路2-架构图（Consul）
![image](https://user-images.githubusercontent.com/48756217/224471543-bf7f25ef-bb8a-4695-9864-69c5bc8e0112.png)
#### Consul需要搭建集群才能存储配置信息，支持简单的K-V形式，不能支撑后期的复杂配置（个人观点，不喜勿喷）

### [架构演变之路3-架构图（Polaris）](https://www.processon.com/embed/62e2406b1e0853070694817c)
#### Polaris使用较复杂，不得不说北极星确实有点杂，感觉做了很多事，但都做好？（个人观点，不喜勿喷）

### [架构演变之路4-架构图（Nacos）](https://www.processon.com/embed/63820dbbf346fb0848acdf25)
#### Nacos是目前最好的方案，使用简单，社区活跃，重要是高性能，高可用的特性（基于事件机制和多级缓存），一个更易于构建云原生应用的动态服务发现、配置管理和服务管理平台，后期便于服务迁移至云原生（个人观点，不喜勿喷）

_Originally posted by @KouShenhai in https://github.com/KouShenhai/KCloud-Platform-Alibaba/discussions/126#discussioncomment-5274208_
      