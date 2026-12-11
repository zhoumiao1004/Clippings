
## 0 整体说明

以下的 Kubernetes 架构图展示了 Kubernetes 集群的所有组件，以及外部系统是如何连接到 Kubernetes 集群的。

![](https://pic3.zhimg.com/v2-96c1f0ebca416324860024c844903b00_1440w.jpg)

首先且最重要的是，你应该了解 Kubernetes 是一个分布式系统。这意味着它有多个组件分布在网络上的不同服务器中。这些服务器可以是虚拟机或裸机服务器。我们称这样的结构为 Kubernetes 集群。

一个 Kubernetes 集群由控制 **`平面节点（Control Plane Nodes）`** 和 **`工作节点（Worker Nodes）`** 组成。

**工作流程概述**

（1） **用户操作** ：用户通过kubectl或其他客户端工具向 [API Server](https://zhida.zhihu.com/search?content_id=245887570&content_type=Article&match_order=1&q=API+Server&zhida_source=entity) 发送请求，如创建Pod、Deployment、Service等。

（2） **API Server处理** ：API Server验证请求，更新etcd中的集群状态。

（3） **Controller Manager响应** ：Controller Manager的控制器检测到状态变化，执行必要的操作，如创建或更新Pod。

（4） **Scheduler调度** ：Scheduler根据资源需求和节点状态，选择合适的节点来运行Pod。

（5） **Kubelet执行** ：Kubelet从API Server获取Pod的期望状态，与容器运行时交互，创建和管理容器。

（6） **Kube-proxy配置网络** ：Kube-proxy根据Service和Endpoint的变化，配置网络规则，实现Pod的网络访问。

（7） **状态反馈** ：Kubelet和Kube-proxy定期向API Server报告节点和Pod的状态，确保集群状态的实时性和一致性。

整个过程涉及多个组件的紧密合作，确保Kubernetes集群能够高效、可靠地运行容器化应用。

## 1 Control Plane

控制平面负责容器编排和维护所需的集群状态。它有以下几个组成部分：

- **`kube-apiserver`**
- **`etcd`**
- **`kube-scheduler`**
- **`kube-controller-manager`**
- **`cloud-controller-manager`**

一个集群由一个或多个控制平面节点组成。

### 1.1 kube-apiserver

[kube-apiserver](https://zhida.zhihu.com/search?content_id=245887570&content_type=Article&match_order=3&q=kube-apiserver&zhida_source=entity) 是 Kubernetes 集群的中心枢纽，它公开了 Kubernetes 的 API。它具有高度可扩展性，能够处理大量的并发请求。

终端用户和其他集群组件都是通过 API 服务器与集群进行通信的。偶尔地，监控系统和第三方服务也可能通过 API 服务器与集群交互。

当你使用 kubectl 来管理集群时，实际上你是在通过 HTTP REST APIs 与 API 服务器进行通信。然而，集群内部的组件，如调度器、控制器等，是使用 gRPC 协议与 API 服务器通信的。

API 服务器与集群中其他组件之间的通信是通过 TLS 进行的，以此来防止未经授权的访问，确保集群的安全性。TLS 提供了加密的数据传输，确保只有经过身份验证和授权的实体才能访问和操作集群资源。这种安全机制对于保护敏感数据和操作至关重要，尤其是在多租户或公共云环境中。
![[assets/深入理解 Kubernetes 架构/file-20261111093903784.png]]

**Kubernetes api-server有以下功能：**

（1）API 管理：公开集群的 API 端点并处理所有 API 请求。API 是版本化的，它支持同时使用多个 API 版本。

（2）认证与授权：API 服务器执行用户认证（使用客户端证书、承载令牌和 HTTP 基本认证）和授权（基于属性的访问控制 ABAC 和基于角色的访问控制 RBAC 的评估）。

（3）处理 API 请求及数据验证：它处理 API 请求并对 API 对象（如 Pod、服务等）的数据进行验证和变异（通过验证和变异准入控制器）。

（4）唯一与 etcd 通信的组件：API 服务器是唯一与 etcd 数据存储直接通信的组件，用于读写集群的状态信息。

（5）控制平面与工作节点组件间的协调：API 服务器协调控制平面组件（如调度器、控制器管理器）与工作节点组件（如 Kubelet、kube-proxy）之间的所有过程。

（6）内置 API 服务器代理：API 服务器内置了一个代理，主要用于允许从集群外部访问 ClusterIP 类型的服务，尽管这些服务通常仅在集群内部可达。

（7）聚合层：API 服务器包含一个聚合层，允许扩展 Kubernetes API 来创建自定义 API 资源和控制器，从而增强 Kubernetes 的功能。

（8）资源变更监视：API 服务器支持监视资源的变更。例如，客户端可以对特定资源建立监视，当这些资源被创建、修改或删除时，会收到实时的通知。

### 1.2 etcd

Kubernetes 是一个分布式系统，为了支持其分布式特性，它需要一个高效、分布式的数据库，比如 etcd。etcd 不仅仅作为后端服务发现的工具，同时也扮演着数据库的角色。可以说，etcd 是 Kubernetes 集群的“大脑”。

etcd 是一个开源的、具有强一致性的分布式键值存储系统。这具体意味着：

- **`强一致性（Strong Consistency）`** ：如果在一个节点上进行了更新，强一致性保证这个更新会立即被传播到集群中的所有其他节点。根据 [CAP 定理](https://zhida.zhihu.com/search?content_id=245887570&content_type=Article&match_order=1&q=CAP+%E5%AE%9A%E7%90%86&zhida_source=entity) ，无法在强一致性、完全可用性（Availability）和分区容忍性（Partition Tolerance）之间同时达到100%的满足，因为这三个特性在分布式系统中通常是相互排斥的。etcd 选择牺牲部分可用性以保持强一致性和分区容忍性。
- **`分布式（Distributed）`** ：etcd 被设计为在多个节点上作为集群运行，同时不牺牲数据一致性。这种分布式架构允许 etcd 在提供高可用性和容错能力的同时，保持数据的强一致性。
- **`键值存储（Key-Value Store）`** ：这是一种非关系型数据库，它以键值对的形式存储数据。etcd 提供了一个键值 API，允许用户通过键来检索和操作对应的值。

etcd 使用 Raft 一致性算法来确保数据的强一致性和高可用性。它采用领导者-成员（leader-follower）模式工作，以实现高可用性并能够承受节点故障。

那么 etcd 是如何与 Kubernetes 协同工作的呢？

简单来说，当你使用 `kubectl` 来获取 Kubernetes 对象的详细信息时，你实际上是从 etcd 中获取这些信息。同样，当你部署一个对象，比如一个 Pod，一个相应的条目就会在 etcd 中被创建。

概括而言，以下是关于 etcd 的一些关键点：

- **`etcd 存储了所有 Kubernetes 对象`** （如 Pods、Secrets、DaemonSets、Deployments、ConfigMaps、StatefulSets 等）的配置、状态和元数据。
- **`etcd 允许客户端使用 Watch() API 订阅事件`** 。Kubernetes 的 API 服务器利用 etcd 的监视功能来跟踪对象状态的改变。
- **`etcd 通过 gRPC 暴露键值 API`** 。此外，gRPC 网关作为一个 RESTful 代理，将所有的 HTTP API 调用转换为 gRPC 消息，这使得 etcd 成为 Kubernetes 的理想数据库。
- etcd 将所有对象存储在 `/registry` 目录键下的键值格式中。例如，名为 Nginx 的 Pod 在默认命名空间中的信息可以找到在 `/registry/pods/default/nginx` 下。

通过这种方式，etcd 成为了 Kubernetes 集群中所有关键信息的中心存储库，确保了集群状态的一致性和可靠性。API 服务器通过与 etcd 的交互，实现了对集群资源的管理和监控，而客户端工具如 `kubectl` 则能够通过 API 服务器间接访问 etcd 中的信息。etcd是Control Plane唯一有状态的组件。

![](https://pic3.zhimg.com/v2-c2f9c964b75983d0c11d7c32e59415fa_1440w.jpg)

### 1.3 kube-scheduler

kube-scheduler 负责在工作节点上调度 Kubernetes 的 Pod。

当你部署一个 Pod 时，你需要指定 Pod 的需求，如 CPU、内存、亲和性、污点与容忍、优先级、持久卷（Persistent Volume，PV）等。调度器的主要任务是识别创建请求，并选择最合适的节点来运行 Pod，确保该节点能满足 Pod 的所有要求。

调度器工作流程的概述：

**（1）pod 创建请求** ：当一个新的 Pod 被创建时，kube-scheduler 收到这个请求。

**（2）预选（Predicates）** ：调度器首先运行一系列预选检查，这些检查包括资源可用性、节点标签匹配、节点条件、污点与容忍等，以确定哪些节点可以运行 Pod。

**（3）优选（Prioritization）** ：对于预选成功的节点，调度器会根据一系列优先级策略进行评分，以决定哪个节点最适合运行 Pod。优先级策略可能包括节点资源利用率、节点负载、Pod 优先级等。

**（4）绑定（Binding）** ：最后，调度器会选择得分最高的节点，并将 Pod 绑定到该节点上。这个绑定操作会通知 kube-apiserver 更新 Pod 的状态，指示它应该在哪个节点上运行。

**（5）Kubelet 执行** ：一旦 Pod 被绑定到一个节点，该节点上的 kubelet 会接收到 Pod 的创建指令，并开始下载镜像、创建容器和启动 Pod。

![](https://pica.zhimg.com/v2-f41a8609d0c9b95c371535b966dc9610_1440w.jpg)

### 1.4 Kube Controller Manager

控制器是一种程序，它运行无限循环的控制回路。这意味着它会持续运行，并监视对象的实际状态与期望状态。如果实际状态与期望状态之间存在差异，控制器会确保 Kubernetes 资源/对象处于期望的状态。

在 Kubernetes 中，控制器是控制循环，它们监视集群的状态，并在必要时作出或请求变更。每个控制器都试图使当前的集群状态更接近期望的状态。

假设你想创建一个 Deployment，你可以在清单 YAML 文件中指定期望的状态（声明式方法）。例如，2 个副本、一个卷挂载、配置映射等。内置的 Deployment 控制器会确保 Deployment 始终处于期望的状态。如果用户更新 Deployment，将其副本数改为 5，Deployment 控制器会识别这一变化，并确保期望状态变为 5 个副本。

Kube 控制器管理器是一个组件，它管理所有 Kubernetes 控制器。诸如 Pod、命名空间、Job、ReplicaSet 等 Kubernetes 资源/对象都是由各自的控制器管理的。此外，Kube 调度器也是一个由 Kube 控制器管理器管理的控制器。

Kube 控制器管理器运行多个控制循环，每个控制循环负责监视特定类型的资源，并确保这些资源的状态与用户定义的期望状态相匹配。例如，ReplicaSet 控制器确保有正确数量的 Pod 运行，而 Job 控制器则确保批处理作业按预期完成。所有这些控制器一起工作，确保集群的自动运维和自我修复能力，从而简化了在 Kubernetes 上运行和管理应用程序的过程。

![](https://pica.zhimg.com/v2-d5a92fb51687639218bf1fa0d4f6ab76_1440w.jpg)

### 1.5 Cloud Controller Manager (CCM)

当 Kubernetes 部署在云环境时，云控制器管理器（Cloud Controller Manager）充当了云平台 API 与 Kubernetes 集群之间的桥梁。

这样，Kubernetes 的核心组件可以独立工作，同时允许云提供商通过插件的方式与 Kubernetes 集成。例如，它提供了一个 Kubernetes 集群与 AWS 云 API 之间的接口。

云控制器的集成使得 Kubernetes 集群能够调配云资源，如实例（用于节点）、负载均衡器（用于服务）和存储卷（用于持久卷）。通过云控制器管理器，Kubernetes 能够利用云服务商提供的各种服务，而无需直接与云服务的底层细节打交道，这极大地简化了在云环境中运行和管理 Kubernetes 集群的过程。

![](https://pic2.zhimg.com/v2-c82ce5b139e75d73e6b4794e0eae1b59_1440w.jpg)

云控制器管理器包含了一组特定于云平台的控制器，这些控制器确保了云特有组件（如节点、负载均衡器、存储等）的期望状态。以下是云控制器管理器中三个主要的控制器：

1. **节点控制器（Node Controller）** ：这个控制器通过与云提供商的 API 通信来更新与节点相关的信息。例如，它负责节点的标签和注解、获取主机名、CPU 和内存的可用性、节点的健康状况等。
2. **路由控制器（Route Controller）** ：它负责在云平台上配置网络路由，这样不同节点上的 Pod 就能够互相通信。这通常涉及到在云网络中设置正确的路由表，以确保 Pod 之间的网络可达性。
3. **服务控制器（Service Controller）** ：它负责为 Kubernetes 服务部署负载均衡器，分配 IP 地址等。当用户在 Kubernetes 中创建一个带有类型为 `LoadBalancer` 的服务时，服务控制器会与云提供商的负载均衡服务交互，以创建一个外部负载均衡器，并将它与 Kubernetes 服务关联起来。

这些控制器共同协作，确保 Kubernetes 集群能够充分利用云平台提供的资源和服务，同时保持集群的高可用性和可扩展性。通过云控制器管理器，Kubernetes 能够与不同的云平台无缝集成，提供一致的用户体验，无论是在 AWS、Azure、GCP 还是其他云服务上运行。

## 2\. Worker Node

Worker节点负责运行容器化的应用程序。工作节点有以下组件：

- **kubelet**
- **kube-proxy**
- **Container runtime**

### 2.1 Kubelet

kubelet 是一个代理组件，它运行在集群中的每一个节点上，它不作为容器运行，而是作为一个守护进程，由 systemd 进行管理。

kubelet 的主要职责是向 API 服务器注册工作节点，并根据从 API 服务器接收到的 Pod 规格（PodSpec，即 YAML 或 JSON 格式的 Pod 定义）工作。PodSpec 定义了应该在 Pod 内运行的容器、它们的资源（如 CPU 和内存限制）以及其他设置，如环境变量、卷和标签。

然后，kubelet 通过创建容器将 PodSpec 带入期望的状态。

简单来说，kubelet 负责以下几点：

- 创建、修改和删除 Pod 的容器。
- 处理存活探针、就绪探针和启动探针。
- 根据读取的 Pod 配置挂载卷，并在主机上为卷挂载创建相应的目录。
- 通过像 cAdvisor 和 CRI 实现的调用，收集并上报节点和 Pod 的状态至 API 服务器。
- kubelet 也是一个控制器，它监视 Pod 的变化，并利用节点的容器运行时来拉取镜像、运行容器等。

除了来自 API 服务器的 PodSpec，kubelet 还可以从文件、HTTP 端点和 HTTP 服务器接受 PodSpec。一个很好的例子是“来自文件的 PodSpec”，即 Kubernetes 的静态 Pod。

静态 Pod 由 kubelet 控制，而不是由 API 服务器控制。

这意味着你可以通过向 kubelet 组件提供 Pod YAML 文件的位置来创建 Pod。然而，由 kubelet 创建的静态 Pod 并不由 API 服务器管理。

这里有一个现实世界中静态 Pod 的使用案例。

在引导控制平面时，kubelet 从位于 `/etc/kubernetes/manifests` 的 PodSpec 启动 api-server、scheduler 和 controller manager 作为静态 Pod。

以下是一些关于 kubelet 的关键点：

- kubelet 使用 CRI（容器运行时接口）gRPC 接口与容器运行时通信。
- 它还暴露了一个 HTTP 端点来流式传输日志，并为客户端提供执行会话。
- 使用 CSI（容器存储接口）gRPC 来配置块存储卷。
- 它使用在集群中配置的 CNI 插件来分配 Pod 的 IP 地址，并为 Pod 设置任何必要的网络路由和防火墙规则。
![](https://picx.zhimg.com/v2-547eee7d001b786f5929633323ffda81_1440w.jpg)

### 2.2 Kube proxy

要理解 Kube-proxy，你需要对 Kubernetes 的 Service 和 Endpoint 对象有基本的了解。

在 Kubernetes 中，Service 是一种方式，用于在内部或对外部流量暴露一组 Pod。当你创建 Service 对象时，它会被分配一个虚拟 IP，称为 ClusterIP。这个 IP 只能在 Kubernetes 集群内部访问。

Endpoint 对象包含了在 Service 对象下的 Pod 组的所有 IP 地址和端口。Endpoint 控制器负责维护 Pod IP 地址（即 Endpoints）的列表，而 Service 控制器负责将 Endpoints 配置到 Service。

你无法 ping ClusterIP，因为它仅用于服务发现，不像 Pod IP 可以被 ping 到。

现在我们来了解一下 Kube-proxy。

Kube-proxy 是一个作为 DaemonSet 在每个节点上运行的守护进程。它是一个实现了 Kubernetes Service 概念的代理组件（即为一组 Pod 提供单一的 DNS 名称和负载均衡）。它主要代理 UDP、TCP 和 SCTP 协议，但并不理解 HTTP。

当你使用 Service（ClusterIP）暴露 Pod 时，Kube-proxy 会创建网络规则，将流量发送到在 Service 对象下分组的后端 Pod（Endpoints）。这意味着所有的负载均衡和服务发现都由 Kube-proxy 处理。

那么 Kube-proxy 是如何工作的呢？

Kube-proxy 与 API 服务器通信，以获取有关 Service（ClusterIP）及其对应的 Pod IP 和端口（Endpoints）的详细信息。它也监控 Service 和 Endpoints 的变化。

Kube-proxy 使用以下模式之一来创建或更新规则，以便将流量路由到 Service 后面的 Pod：

- **IPTables** ：这是默认模式。在 IPTables 模式下，流量由 IPtables 规则处理。这意味着为每个 Service 都会创建 IPtables 规则。这些规则捕获发往 ClusterIP 的流量，然后将其转发到后端 Pod。在这个模式下，Kube-proxy 会随机选择后端 Pod 来做负载均衡。一旦建立连接，请求就会继续发送到同一个 Pod，直到连接终止。
- **IPVS** ：对于服务超过 1000 个的集群，IPVS 提供了性能改进。它支持以下几种后端负载均衡算法：
- rr：轮询
	- lc：最少连接（最少的打开连接数）
	- dh：目标哈希
	- sh：源哈希
	- sed：最短预期延迟
	- nq：永不排队
- **Userspace** （遗留模式，不推荐）
- **Kernelspace** ：此模式仅适用于 Windows 系统。

Kube-proxy 的这些模式提供了不同的性能特征和功能，可以根据集群的具体需求选择最合适的模式。

![](https://pic2.zhimg.com/v2-2eda94f56244584abe1b37c1ce3a2c0d_1440w.jpg)

### 2.3 Container Runtime

你可能已经了解过 Java 运行时（JRE），它是主机上运行 Java 程序所需的软件。同样地，容器运行时是一个软件组件，用于在主机上运行容器。

容器运行时在 Kubernetes 集群的所有节点上运行。它的职责包括从容器仓库拉取镜像、运行容器、为容器分配和隔离资源，以及管理主机上容器的整个生命周期。

为了更好地理解这一点，让我们来看看两个关键概念：

- **容器运行时接口（CRI）** ：它是一组允许 Kubernetes 与不同容器运行时交互的 API。它使得不同的容器运行时可以与 Kubernetes 互换使用。CRI 定义了用于创建、启动、停止和删除容器的 API，以及用于管理镜像和容器网络的 API。
- **开放容器倡议（OCI）** ：它是一套容器格式和运行时的标准。

Kubernetes 支持多种符合容器运行时接口（CRI）的容器运行时（如 CRI-O、Docker Engine、containerd 等）。这意味着，所有这些容器运行时都实现了 CRI 接口，并且暴露了 gRPC CRI API（运行时和镜像服务端点）。

那么 Kubernetes 是如何利用容器运行时的呢？

正如我们在 kubelet 部分所学到的，kubelet 代理负责使用 CRI API 与容器运行时交互，以管理容器的生命周期。它还从容器运行时获取所有容器信息，并将其提供给控制平面。

让我们以 CRI-O 容器运行时接口为例。下面是对容器运行时如何与 Kubernetes 协同工作的高层次概述：

当 Kubernetes 需要在节点上运行 Pod 时，kubelet 会与容器运行时通信，使用 CRI API 来执行以下操作：

- 拉取 Pod 中容器的镜像；
- 创建容器；
- 配置容器的网络和存储；
- 启动容器；
- 监控容器的运行状态；
- 当需要时停止或删除容器。

容器运行时（如 CRI-O）负责执行具体的容器操作，而 kubelet 则作为 Kubernetes 控制平面和容器运行时之间的桥梁。通过这种设计，Kubernetes 能够灵活地支持不同的容器运行时，同时保持其核心逻辑与具体容器运行时实现的解耦。

例如，当 Kubernetes 需要拉取一个容器镜像时，它会通过 CRI API 向容器运行时发送请求，容器运行时则负责从指定的仓库下载镜像，并将其保存在本地。类似地，当 Kubernetes 需要启动一个容器时，它会发送启动请求给容器运行时，后者则会根据请求中的参数配置容器环境并启动容器进程。

通过 CRI，Kubernetes 能够与任何遵循 OCI 标准的容器运行时进行交互，这使得 Kubernetes 具有高度的可移植性和可扩展性，可以在不同的容器运行时和云环境中运行。

![](https://pic3.zhimg.com/v2-8338e84a120d763cd7d0f4aa6c0c4610_1440w.jpg)
