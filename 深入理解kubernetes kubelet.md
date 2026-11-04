
![](https://pic4.zhimg.com/v2-10e9e02f09e7372defc670f5ccf0ff09_1440w.jpg)

图片来源 k8s.io

在我之前的文章中，详细讲解了k8s的调度和资源管理。 `Pod` 调度阶段完成后，k8s需要在宿主机上创建调度并启动容器。以上就是核心组件的主要功能 `kubelet` 。今天让我们深入探讨一下。

## kubelet的作用

`kubelet` 是在每个节点上运行的主要“节点代理”（node agent）。它可以使用 [apiserver](https://zhida.zhihu.com/search?content_id=220226562&content_type=Article&match_order=1&q=apiserver&zhida_source=entity) 和主机名之一（或者覆盖主机名的标志、云提供商的特定逻辑）注册节点。它有以下作用：

- 监视分配给节点的 `Pods`
- 挂载需要挂载到 `Pod` 的存储卷
- 下载 `Pod` 的密钥
- 通过 docker/rkt 运行 [pod](https://zhida.zhihu.com/search?content_id=220226562&content_type=Article&match_order=1&q=pod&zhida_source=entity) 中的容器
- 定期执行 [liveness probe](https://zhida.zhihu.com/search?content_id=220226562&content_type=Article&match_order=1&q=liveness+probe&zhida_source=entity)
- 报告 Pod 状态
- 报告 Node 状态

## kubelet控制流程

当然， `kubelet` 它本身也是按照“控制器”模式工作的。其实际工作原理可以用下图所示的示意图表达清楚。

![](https://pic1.zhimg.com/v2-3394ff5006a1b0bfc25e9f5c149e97c0_1440w.jpg)

可以看到， kubelet 的工作核心是一个控制循环，即： **SyncLoop** 。驱动该控制回路运行的事件包括四种类型：

- `Pod` 更新事件
- `Pod` 生命周期变化
- `kubelet` 自行设定的执行周期
- 定期清理活动

所以，和其他controller类似，在 `kubelet` 启动的时候，首先要做的就是设置 **Listers** ，也就是为它关心的各种事件注册 **[Informer](https://zhida.zhihu.com/search?content_id=220226562&content_type=Article&match_order=1&q=Informer&zhida_source=entity)** 。这些 **Informer** 是 SyncLoop 需要处理的数据来源。

此外， `kubelet` 还负责维护子控制回路（图中的小圆圈）。这些控制回路的名称一般称为XX Manager，如Volume Manager、Image Manager、Node Status Manager等。

不难想到，这些控制回路的职责就是通过controller方式完成 kubelet 的一个特定的职责。

例如， **节点状态管理器** 负责响应 Node 的状态变化，然后收集 Node 的状态并通过 Heartbeat 报告给 `APIServer` 。再比如 **CPU管理器** ，负责维护Node CPU核心的信息，以便 `Pod` 通过cpuset请求CPU核心时，它能正确管理CPU核心的使用率和可用性。

## 监视机制

`kubeletPod` 通过监视机制监听与其相关的对象的变化。当然，监视的过滤条件是 Pod 的 `nodeName` 字段和它自己一样。 `kubelet` 会将这些 `Pod` 信息缓存在它的内存中。

当一个 Pod 被调度并绑定到一个节点时，这个 Pod 的更改会触发 kubelet 在控制循环中注册的处理进程，也就是上图中的 HandlePods 部分。此时，通过检查 kubelet 内存中 Pod 的状态，kubelet 可以确定这是一个新调度的 Pod，并触发处理进程中与 ADD 事件对应的处理逻辑。

在具体流程中，kubelet 会启动一个名为 **Pod Update Worker** 的单独 Goroutine 来完成 Pod 处理工作。例如，如果是 ADD 事件，kubelet 会为这个新 Pod 生成对应的 Pod 状态，并检查 Pod 声明的卷是否准备就绪。然后，调用较低级别的容器运行时（例如 Docker）开始创建此 Pod 定义的容器。

如果是 UPDATE 事件，kubelet 会调用较低级别的容器运行时，根据 Pod 对象的具体变化重建容器。

这里需要注意的是，kubelet 调用的是低级容器运行时的执行进程，并 **不直接调用 Docker 的 API** ，而是通过一组名为 [CRI](https://zhida.zhihu.com/search?content_id=220226562&content_type=Article&match_order=1&q=CRI&zhida_source=entity) （容器运行时接口）的 gRPC 接口间接执行。

## Kubelet 架构

整个 kubelet 架构如下所示：

![](https://picx.zhimg.com/v2-3db74d043a0ba139152ca531d8053411_1440w.jpg)

图片来源 CNblogs

它可以分为不同的模块，模块之间协同完成kubelet的所有功能。

## Container Runtime Interface

k8s 将 kubelet 在容器上的操作统一并抽象为一个名为 CRI 的接口。这样，kubelet 只需要处理这个接口。至于具体的容器项目，比如 Docker、rkt 和 runV，他们只需要自己提供这个接口的实现，然后把 gRPC 服务公开给 kubelet。 k8s 和 kubelet 本身的架构可以用示意图来描述，如下所示。

![](https://picx.zhimg.com/v2-a92143f569d3bea97b546a9bde7cd301_1440w.jpg)

你可以看到，当 k8s 通过编排进程创建一个 Pod 时，调度器会选择一个特定的节点让 Pod 运行。这时，kubelet 当然会使用 **SyncLoop** 来确定需要执行的具体操作，比如创建一个 Pod。此时，kubelet 会调用一个名为 **GenericRuntime** 的通用组件来发起 CRI 请求来创建 Pod。

如果您使用的容器项目是 Docker，则名为 **[dockershim](https://zhida.zhihu.com/search?content_id=220226562&content_type=Article&match_order=1&q=dockershim&zhida_source=entity)** 的组件负责响应此请求。它将取出 CRI 请求的内容，然后将其组装成 Docker API 请求并将其发送到 Docker 守护进程。

更常见的方案是，您需要在每个主机上安装一个单独的组件，负责响应 CRI。此组件通常称为 **CRI shim** 。顾名思义， **CRI shim** 的工作是充当 kubelet 和容器项目之间的“垫片（shim）”。因此，它的作用只是实现 CRI 指定的每个接口，然后将特定的 CRI 请求“转换”为后端容器项目的请求或操作。
