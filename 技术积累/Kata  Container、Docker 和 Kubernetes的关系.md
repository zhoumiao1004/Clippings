
- **什么是 [Kata Containers](https://zhida.zhihu.com/search?content_id=186556611&content_type=Article&match_order=1&q=Kata+Containers&zhida_source=entity) ？**

简而言之，Kata 是一个容器运行时（ `runtime` ），旨在提供容器更强的隔离性的同时仍然支持容器的性能和效率。但 Kata 又不仅仅是容器运行时，因为尽管 Kata 在大多数方面与其他运行时相似，但还是有一个关键区别：Kata 运行时在容器之间实施了更深层次的隔离,他的核心思想是为每一个容器运行一个独立的虚拟机,从而避免共享内核。

主要通过两种方式做到这一点：

1. 在 Kata 中，每个容器都拥有自己的内核，而不是使用 `cgroups` 与主机或其他容器共享主机系统的内核。通过扩展，每个容器也获得自己的 I/O、内存访问和其他低级资源。
2. 在大多数情况下，Kata Containers还可以利用硬件级虚拟化（即内置在 CPU 中并使用 VT 扩展提供的虚拟化）提供的安全功能。

Kata 在完成这两项工作的同时又避免了传统虚拟化带来的大量资源消耗和较长的启动时间。这就使得开发人员和 IT 团队能够既能享受传统容器运行时的灵活性，又而不必担心一个容器中的漏洞会影响同一主机上运行的其他容器。

- **Kata 与Docker以及其他的容器运行时**

Kata 与Docker最大的区别在于Kata 只是一个运行时，而 Docker是创建、编排和管理容器化应用程序的一整套工具。Kata与Docker以及其他的运行时之间主要有以下区别：

1. **安全性和隔离性** ：Kata 拥有更深层次的隔离和安全。
2. **支持的操作系统：** Kata 仅在 Linux 上运行。其他一些容器运行时，例如 [containerd](https://zhida.zhihu.com/search?content_id=186556611&content_type=Article&match_order=1&q=containerd&zhida_source=entity) ，同时支持 Linux 和 Windows。
3. **支持的架构** ： Kata 可以在使用 x86\_64 架构构建的 CPU 上运行，也可以在 ARM、IBM p 系列和 IBM z 系列架构上运行。大多数其他容器运行时仅提供对 x86\_64 的完全支持。（有些也支持 ARM，但在大多数情况下存在局限性。）
4. **支持的企业** ：从生态系统的角度来看，Kata 之所以脱颖而出，是因为该项目由 [OpenStack 基金会](https://zhida.zhihu.com/search?content_id=186556611&content_type=Article&match_order=1&q=OpenStack+%E5%9F%BA%E9%87%91%E4%BC%9A&zhida_source=entity) 领导，该基金会是一家以监督 OpenStack [私有云平台](https://zhida.zhihu.com/search?content_id=186556611&content_type=Article&match_order=1&q=%E7%A7%81%E6%9C%89%E4%BA%91%E5%B9%B3%E5%8F%B0&zhida_source=entity) 开发而闻名的非营利组织。近年来，OpenStack 的影响力有所下降，而 Kata 可能是 OpenStack 基金会在以容器为中心的现代时代重新确立其相关性的方式（迄今为止，该时代一直由 [Kubernetes](https://zhida.zhihu.com/search?content_id=186556611&content_type=Article&match_order=1&q=Kubernetes&zhida_source=entity) 背后的开源组织 [云原生计算基金会](https://zhida.zhihu.com/search?content_id=186556611&content_type=Article&match_order=1&q=%E4%BA%91%E5%8E%9F%E7%94%9F%E8%AE%A1%E7%AE%97%E5%9F%BA%E9%87%91%E4%BC%9A&zhida_source=entity) 主导）. 目前尚不清楚 Kata 的起源对于该技术的实际使用方式可能意味着什么（如果有的话），但它可能会对构建该技术的哪些集成产生影响。

- **Kata 与 Kubernetes**

尽管 Kata 和 Kubernetes 是在不同组织的主持下开发的，但它们并不是竞争的关系。Kata 是一个容器运行时，而 Kubernetes 是一个可以与许多不同运行时创建的容器一起工作的 [容器编排器](https://zhida.zhihu.com/search?content_id=186556611&content_type=Article&match_order=1&q=%E5%AE%B9%E5%99%A8%E7%BC%96%E6%8E%92%E5%99%A8&zhida_source=entity) 。用更专业的术语来说，Kata 遵循 Kubernetes 支持的 [开放容器计划](https://zhida.zhihu.com/search?content_id=186556611&content_type=Article&match_order=1&q=%E5%BC%80%E6%94%BE%E5%AE%B9%E5%99%A8%E8%AE%A1%E5%88%92&zhida_source=entity) (OCI) 标准。因此，可以使用 Kubernetes 非常轻松地编排 Kata 容器。Kata 项目有一个 [预构建的部署配置](https://link.zhihu.com/?target=https%3A//github.com/kata-containers/packaging/tree/master/kata-deploy%23kubernetes-quick-start) ，供使用者在 Kubernetes 下测试 Kata。
