## 写在前面

---

- 博文内容涉及 `AI Agent` 沙箱基础设施：
- 重点梳理三条主流路线： `MicroVM、增强型容器、All-in-One 沙箱`
- 通过 `E2B、Modal、AIO Sandbox` 三个代表性方案理解“安全、性能、体验”的取舍逻辑
- 理解不足小伙伴帮忙指正:),生活加油

**我看远山，远山悲悯**

持续分享技术干货，感兴趣小伙伴可以关注下 ^\_^

---

在做 `AI Agent` 时，模型效果是需要关注的，但是“执行环境”也是一个需要考虑的方向：

- `Agent` 需要能跑代码、开浏览器、操作文件、联网访问 `API` ；
- 这些能力越完整，风险面就越大；
- 如果隔离做得不够， `Agent` 的一个错误动作可能直接影响宿主机或生产数据。

这里我们从底层隔离技术出发，理解不同方案在工程上的真实边界，对一些隔离技术进行简单认知。

## 一、为什么 Agent 场景会把隔离问题放大

传统 `Web` 服务的执行路径相对固定，入口、权限、资源模型都可控。 `Agent` 场景不同，它的执行路径高度动态，且常常由自然语言驱动，具备下面几个特点：

1. 运行代码是常态，不是例外；
2. 工具调用链很长（ `Shell` 、 `Browser` 、 `DB` 、 `MCP` 、 `IDE` ）；
3. 状态持续存在（会话、缓存、工作区）；
4. 用户输入可能直接影响执行决策（ `Prompt Injection` 风险）。

这意味着“进程隔离”本身不够，必须进一步考虑：

- `内核攻击面` 是否可控；
- `资源抢占` 是否可控；
- `会话生命周期` 是否可控；
- 工具之间 `数据边界` 是否可控。

也正因为这些约束是同时出现的，后面讨论隔离路线时就不能只看“能不能跑”，而要同时看 `安全边界` 、 `性能开销` 和 `工程交付方式` 。所以下一节先把几类常见方案拆开，避免把不同层次的能力混成一个概念。

## 二、一些术语：容器、MicroVM、增强型容器、All-in-One 沙箱

### 2.1 传统容器（Docker / containerd）

核心机制是 `Linux Namespace + Cgroups + Capability + Rootfs` 。

优点是启动快、密度高、成本低；缺点是共享宿主内核，安全边界依赖内核与运行时配置质量,比如 `runc`

![](https://pic2.zhimg.com/v2-8d848f3f32a9228c35b359d91825a469_1440w.jpg)

利用 `Linux` 内核特性，来隔离进程：

- `Namespace` ：资源和信息的可见性隔离，通过namespace隔离，容器中的应用只能看到分配到该容器的资源、其他主机上的信息在容器中不可见。常用的namespace有PID(进程号)、MNT(挂载点)、NET(网络)、UTS(主机名)和IPC(跨进程通信)等
- `Cgroups` ：资源使用量的隔离，通过cgroup、限制了容器使用的资源量，通过不同的子系统，限制不同的资源。包括CPU、内存、io带宽、大页、fd 数等等
- `Capability` ：权限限制(最低特权原则)，Capability是Linux系统设计的一种安全机制。它定义了一组 `特权标记`,可以 `细粒度控制进程对系统资源的访问权限` ，通过对进程的capability定义，限制容器中的进程调用某些系统调用，以达到 `容器进程无法逃逸到主机` 的目的，比如容器中的进程是不具有以下 `capability` 的： SYS ADMIN/MKNOD/SYS RESOURCE/SYS MODULES.…

容器主进程

```
1   1898   1898   1034 ?            -1 Sl       0   0:34 /usr/bin/containerd-shim-runc-v2 -namespace moby -id 057fb
1898   1957   1957   1957 ?            -1 Ss   65535   0:00  \_ /pause
   1   2013   2013   1034 ?            -1 Sl       0   2:58 /usr/bin/containerd-shim-runc-v2 -namespace moby -id 7d167
2013   2080   2080   2080 ?            -1 Ss       0   0:17  \_ haproxy -W -db -f /usr/local/etc/haproxy/haproxy.cfg
2080   2133   2080   2080 ?            -1 Sl       0  48:48      \_ haproxy -W -db -f /usr/local/etc/haproxy/haproxy.c
```

**适合：内部受信任任务,高并发短任务,对单实例安全边界要求不极端的场景。**

### 2.2 增强型容器（gVisor）

目标是“尽量保留容器速度，同时增强系统调用和内核边界防护”。 以 gVisor 为例，强调通过用户态内核层拦截 `syscall` ，降低直接触达宿主内核的风险。

[gvisor.dev/](https://link.zhihu.com/?target=https%3A//gvisor.dev/)

`gVisor` ：是Google开源的一款安全容器运行时(runtime),它使用了 `系统调用拦截(System call filtering)` 这一技术来实现容器安全隔离。

- `gVisor` 通过内核模块注入方式,在 `用户空间和内核空间` 之间插入一个 `中间层` 。
- 这个中间层对所有从容器发起的 `系统调用` 请求进行拦截和 `filtering` 。
- 根据预先定义的安全策略,选择性通过或拒绝这些系统调用请求,限制容器对内核资源的访问。

通过这种方式:

- `gVisor` 无需真正 `virtualize` 内核功能,性能开销小。
- 但能实现丰富的安全隔离,如文件系统读写限制、网络隔离等。

所以总体来说,`gVisor` 采用轻量级的 `系统调用过滤` 技术,在不影响性能的情况下,有效地隔离和限制容器对系统资源的访问,从而有效提升容器安全性。

1. `虚拟内核` ：设置进程的4种模式， `HRO` 、 `HR3` 、 `GRO` 、 `GR3` ，通过拦截 `系统调用` ，实现了一个虚拟内核，用户进程与 `host kernel` 不直接交互
2. 拦截系统调用的方式： `ptrace` 、 `kvm`
3. 优点：额外内存消耗小，容器启动速度快
4. 缺点：系统调用慢，导致 `IO` 、网络等性能差，由于是模拟内核，有 `POSIX` 兼容性问题

**适合：需要更高密度,又不满足于裸容器默认隔离,对成本和安全要平衡的团队。**

### 2.3 MicroVM（Firecracker / libkrun / Kata 一类）

微型虚拟机， `MicroVM` 是专为 `云原生` 、 `安全容器` 设计的“极致轻量化虚拟机”，和传统 `VM` 核心区别在于：它只保留 `VM` 最关键的独立内核与硬件隔离能力，砍掉了 `BIOS` 、主板、外设等全部冗余硬件模拟，启动从秒级降到毫秒级，内存从 `GB` 级压到 `MB` 级；而传统 `VM` 是完整模拟整套计算机硬件，能运行任意操作系统，但更重、更慢、资源开销更大。简单说：传统 `VM` 追求“全能通用”， `MicroVM` 追求“轻、快、安全、高密度”，专门适配容器、 `Serverless` 等云原生场景。

传统 `VM` 为了追求通用性，会完整模拟 `BIOS` 、主板、各类外设等硬件，让虚拟机看上去与一台真实物理机完全一致，从而支持安装任意操作系统、图形界面和各类驱动程序，但也因此体积大、启动慢、资源开销高。而 `MicroVM` 专为云原生安全容器与 `Serverless` 场景设计，只保留 `CPU` 、内存、网络等最核心的隔离能力，砍掉所有非必要的硬件模拟，在保留独立内核与强隔离的同时，实现毫秒级启动、极低资源占用和高密度部署，真正做到安全如虚拟机，体验如容器。

\*\* `Firecracker` \*\*：最轻最快的 `MicroVM` 引擎， `Serverless` 首选，

\*\* `libkrun` \*\*：给现有容器 `runc` 一键加 `VM` 隔离的轻量库。

\*\* `Kata` \*\*：兼容 `OCI/K8s` 的“容器体验、VM 安全”标准 `runtime` 。

除了这几个更底层、偏基础设施层的代表方案，围绕 `MicroVM` 还演化出几条很有代表性的产品路线：

- \*\* `CodeSandbox` \*\*：官网 [codesandbox.io/](https://link.zhihu.com/?target=https%3A//codesandbox.io/) 。它率先通过 `userfaultfd` 技术实现了“ `写后即复制` ”虚拟机克隆能力，能够在大约 `1.5s-2s` 内创建运行中虚拟机的副本，并进一步结合 `共享内存` 优化来降低恢复与分支切换成本。
- \*\* `Vercel Sandbox` \*\*：官网 [vercel.com/sandbox/](https://link.zhihu.com/?target=https%3A//vercel.com/sandbox/) ，。它把 `Firecracker` 微型虚拟机与 `Vercel` 自身的构建基础设施集成起来，核心用途就是安全执行 `不可信代码` 、 `用户上传代码` 和由 `AI` 生成的代码。
- \*\* `Microsandbox` \*\*：项目主页 [github.com/microsandbox](https://link.zhihu.com/?target=https%3A//github.com/microsandbox/microsandbox) 。这是一个正在崛起的开源项目（ `GitHub 4.3k+ stars` ），基于 `libkrun` 微虚拟机技术构建，提供 `硬件级别隔离` 能力，启动时间可做到 `<200ms` ，并且明显偏向 `自托管部署` 场景，适合希望完全掌控底层基础设施的团队。

本质还是虚拟化，但比传统 `VM` 轻得多。它保留了“独立内核”这个关键安全边界，同时把启动时间和资源开销压到云原生可接受范围。

`Kata-runtime` ：一种基于 `虚拟化` 的安全隔离的 `OCI runtime spec` 的实现。

![](https://pic2.zhimg.com/v2-2c51008455f7bc1e562c55e6f1adefaf_1440w.jpg)

1. `虚拟化隔离` ：每个 `Pod` 都运行在一个独立的 `虚拟机` 中，提供虚拟化接口对接不同的虚拟化实现，包括 `qemu` 、 `cloud hypervisor` 、 `firecracker` 等等
2. `轻量化` ：为了达到和容器近似的使用体验，需要对各组件进行裁剪，达到轻量化和启动加速的目的，对于 `hypervisor` ，去除通用虚拟化的各种不必要的设备、总线等。对于 `guest kernel` ，也裁剪了大量不需要的驱动和文件系统模块。而运行在虚拟机中的 `1` 号进程（一般为 `kata-agent` ），资源占用可小于 `1MB` 。
3. 主机资源访问：通过 `virtio` 、 `vfio` 等方式访问主机资源，如 `virtio-blk` （块设备）、 `virtio-fs` （文件）、 `virtio-net` （网络）、 `vfio` （物理设备）、 `vhost-user` （用户态网络或存储）

**适合：公网多租户代码执行,不可信输入驱动的 Agent,对“容器逃逸”容忍度接近 0 的场景。**

### 2.4 All-in-One 沙箱（终端 + 浏览器 + IDE 一体化）

`All-in-One` 沙箱不是新的内核隔离原语，它更像一种 `工程交付形态` ：把 Agent 常用能力（ `Shell、Browser、Filesystem、IDE、调试代理` ）放进同一个会话工作区。

这类方案常见于 `Agent` 开发和人机协同场景，核心目标不是极限性能，而是减少跨工具切换成本和状态同步成本。比如 `AIO Sandbox`

一个典型 AIO 沙箱通常包含三层：

1. `隔离层` ：底层仍然基于容器、增强型容器或 `MicroVM` ；
2. `会话层` ：提供工作区生命周期（创建、续期、销毁、快照）；
3. `能力层` ：暴露终端、浏览器、文件读写、端口转发、调试入口等统一接口。

可以用下面的简化链路理解：

```
用户/Agent 请求
    -> 分配会话工作区(\`Session\`)
    -> 统一挂载终端+浏览器+文件系统
    -> 执行工具调用与代码任务
    -> 记录审计日志 / \`Trace\`
    -> 超时或完成后回收
```

这类形态的主要收益：

- 工具之间共享同一份文件视图，避免“这个步骤生成的文件下个步骤看不到”；
- 调试链路连续，复现问题时不需要在多套环境来回对齐；
- 便于为每个会话做统一限额（ `CPU` / 内存 / 时长 / 网络策略）。

它的边界也要提前说明：

- AIO 解决的是“协同与体验”问题，不自动等价于“更强隔离”；
- 若底层仍是默认容器配置，面对不可信代码时安全边界可能不足；
- 会话持久化能力增强后，必须同步加强凭据清理和审计留痕。

**适合：重交互研发流程、教学/演示环境、需要浏览器与终端联动的 Agent 工具链。**

看到这里可以先得出一个中间结论： `传统容器` 、 `增强型容器` 、 `MicroVM` 、 `All-in-One` 其实分别解决的是四类不同问题。前两者更偏执行隔离，后两者分别偏强安全边界和统一工作区交付。理解这一点之后，再进入选型和案例部分会更顺。

## 三、如何选择合适的方案

可以把方案选择归纳成三维：

- `安全边界` ：能否承受恶意代码；
- `启动/弹性` ：冷启动和扩缩容速度；
- `工程体验` ：开发者是否容易集成与排障。

一个简化认知模型：

```
安全边界:  MicroVM > 增强型容器 > 传统容器
启动速度:  传统容器 > 增强型容器 > MicroVM (一般情况下)
集成成本:  托管平台最低，自建方案最高
```

这不是绝对顺序。工程上常见做法是“混用”：

- 高风险执行走 `MicroVM` ；
- 批量内部任务走 `增强型容器` ；
- 本地联调/开发场景走 `AIO Sandbox` 。

容器沙箱方案的选择可从安全边界、启动弹性、工程体验三个维度判断,实际工程中一般采用混合架构：高风险、不可信负载使用 `MicroVM` 强隔离；内部批量任务使用增强型容器平衡安全与性能；开发与本地联调则采用轻量化沙箱，从而在安全、效率与成本间实现最优匹配。

不过抽象模型只解决“怎么想”，还没有解决“怎么落地”。所以接下来我不再停留在路线名词层，而是选三个更具体的代表方案来展开： `E2B` 代表 `MicroVM` 路线， `Modal + GKE Sandbox` 代表增强型容器路线， `AIO Sandbox` 代表 `All-in-One` 路线。

## 四、案例一：E2B（MicroVM 路线代表）

如果说 `MicroVM` 代表的是“先把安全边界立住，再尽量把启动和成本压下来”，那么 `E2B` 就是这条路线在 `AI Agent` 时代的一个典型产品化形态。它面向代码执行、浏览器操作、数据处理等 `Agent` 任务，核心目标是把“不可信执行”放进默认隔离、生命周期可控的沙箱里，而不是直接暴露给宿主机。

[e2b.dev/docs](https://link.zhihu.com/?target=https%3A//e2b.dev/docs)

`E2B` 官方文档把 `Sandbox` 定义为“按需创建的快速、安全 `Linux VM` ”，底层基于 `Firecracker MicroVM` 。它通过裁剪传统 `VM` 中不必要的硬件模拟，只保留 `CPU` 、内存、网络等核心能力，在保留独立内核和强隔离边界的同时，把启动延迟和资源占用压到云原生场景可接受的范围。

从工程形态上看， `E2B` 可以理解为三层：

- `SDK 层` ：提供 `Python` / `JavaScript` 接口，负责创建、管理和销毁沙箱；
- `控制平面` ：负责调度、模板、权限、生命周期和配额管理；
- `执行平面` ：由大量 `Firecracker MicroVM` 组成，每个沙箱拥有独立文件系统和执行上下文。

它真正有价值的地方，不只是“用了 `MicroVM` ”，而是把 `MicroVM` 封装成了开发者可直接调用的能力单元：

- 默认隔离：适合执行 `AI` 生成代码、第三方脚本、临时任务；
- 生命周期可控：支持超时、暂停、恢复、状态保留；
- 环境更完整：能安装依赖、读写文件、运行命令，甚至承载浏览器类工具。

所以 `E2B` 更适合这样一类场景：任务输入不完全可信，但你又希望保留接近真实 `Linux` 环境的执行能力，比如 `Code Interpreter` 、自动修复 `Agent` 、网页操作 `Agent` 、插件执行平台等。

### 4.1 路线级经典案例：AWS Lambda

如果要给 `MicroVM` 路线选一个最经典、最有说服力的工业案例， `AWS Lambda` 几乎绕不过去。 `AWS` 官方明确说明， `Lambda` 默认执行环境使用 `Firecracker MicroVM` ，其目标正是为多租户 `Serverless` 任务同时提供强隔离、快速启动和高密度运行能力。

[aws.amazon.com/lambda/f](https://link.zhihu.com/?target=https%3A//aws.amazon.com/lambda/features/)

这个案例之所以经典，不只是因为规模大，更因为它证明了一件事： `MicroVM 并不是实验性概念，而是已经在超大规模生产环境里被验证过的隔离基础设施。` 从这个角度看， `E2B` 更像是把 `Lambda` 背后的这条技术路线，进一步延展到了 `AI Agent` 和代码沙箱领域。

### 4.2 典型工作流

```
请求到达 -> 分配/启动沙箱 -> 注入代码 -> 执行 -> 回传结果 -> 回收实例
```

在这种模型下，最重要的是：

- 会话生命周期控制（超时、销毁、复用）；
- 文件系统隔离；
- 网络策略默认最小权限。

### 4.3 示例：执行不可信代码（示意）

```
from e2b_code_interpreter import Sandbox

code = """
import os
print("cwd:", os.getcwd())
print("files:", os.listdir("."))
while True:
    pass
"""

sandbox = Sandbox(timeout=5)
try:
    result = sandbox.run_code(code)
    print(result.logs.stdout)
finally:
    sandbox.close()
```

这类接口的价值在于：你无需自己管理 `Firecracker` / `KVM` 等底层细节，也能拿到“默认隔离 + 生命周期可控”的执行单元。

不过， `MicroVM` 这条路线虽然安全边界更强，但并不总是所有团队的第一选择。很多时候，业务需要的是“比默认容器更安全”，同时又尽量不改变现有容器化研发方式。顺着这个思路往下看，就能自然过渡到增强型容器路线。

## 五、案例二：Modal（增强型容器路线代表）

和 `E2B` 先强调“强隔离”不同， `Modal` 更强调的是“让开发者用尽量低的心智负担拿到隔离执行能力”。它把镜像、依赖、资源、执行入口统一进 `Python` 工作流里，让团队可以像写普通应用一样声明云端任务。

[modal.com/docs](https://link.zhihu.com/?target=https%3A//modal.com/docs)

从官方文档看， `Modal` 的 `Sandbox` 是用于执行不可信代码的安全容器，底层安全模型建立在 `gVisor` 之上。也就是说，它并不是走独立内核的 `MicroVM` 路线，而是通过增强型容器运行时，在尽量保留容器速度和开发体验的同时，提高系统调用层面的隔离能力。

这类方案的典型价值在于：

- 开发接口更自然：镜像、依赖、入口、资源都能直接在代码里声明；
- 运维负担更低：扩容、回收、调度由平台托管；
- 安全与效率更平衡：比默认容器更稳，比 `MicroVM` 更轻。
```
import modal

app = modal.App("agent-task")
image = modal.Image.debian_slim().pip_install("requests")

@app.function(image=image, timeout=300, sandbox=True)
def run_step(url: str):
    import requests
    return requests.get(url, timeout=10).status_code

if __name__ == "__main__":
    with app.run():
        print(run_step.remote("https://example.com"))
```

这条路线的关键收益不是“底层名字本身”，而是把“隔离执行 + 资源调度 + 生命周期管理”做成统一开发接口。

所以 `Modal` 更适合内部任务平台、 `AI` 批处理、模型后处理、定时作业、数据流水线，以及对公网多租户对抗强度没那么极端、但仍然希望提高默认隔离水位的团队。

### 5.1 路线级经典案例：GKE Sandbox

如果要给“增强型容器”选一个最经典的工业案例， `GKE Sandbox` 是更标准的代表。 `Google` 在 `GKE` 中把 `gVisor` 作为 `Pod` 的额外隔离层提供出来，本质上就是在 `Kubernetes` 原有容器体验之上，补上一层更强的 `syscall` 边界和运行时保护。

这个案例的代表性在于，它清楚展示了增强型容器路线的核心价值主张： `不推翻容器生态，不重建整套虚拟化体系，而是在现有容器平台里，以相对可控的代价换取更高的安全边界。`

### 5.2 典型工作流

如果把 `Modal` 这类增强型容器平台抽象成一条工程链路，它通常长这样：

```
开发者声明函数/镜像
    -> 平台构建运行镜像
    -> 调度到隔离容器运行时
    -> 注入参数、依赖和资源限制
    -> 执行业务函数
    -> 返回结果并自动回收实例
```

这条工作流的重点不是“你是否直接接触 `gVisor` ”，而是平台已经把下面几件事收敛成统一能力：

- `镜像构建`
- `资源声明`
- `隔离执行`
- `结果回传`
- `生命周期回收`

所以增强型容器路线最适合那种需求：你希望保留接近容器的启动速度和开发体验，同时又不想直接把不可信任务裸跑在默认容器之上。

### 5.3 在 GKE Sandbox 中运行一个隔离 Pod

在 `GKE` 里， `Sandbox Pod` 的核心思路并不复杂：

- 集群里准备一组支持 `gVisor` 的节点
- 工作负载通过 `RuntimeClass` 指定使用 `gvisor`
- 业务容器仍然按普通 `Kubernetes Pod` 方式声明

也就是说，对开发者最直接的感知通常就是： **多了一个 `runtimeClassName: gvisor` 。**

下面是一个最小 `Pod` 示例：

```
apiVersion: v1
kind: Pod
metadata:
  name: nginx-gvisor-demo
  labels:
    app: nginx-gvisor-demo
spec:
  runtimeClassName: gvisor
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
      resources:
        requests:
          cpu: "100m"
          memory: "128Mi"
        limits:
          cpu: "500m"
          memory: "256Mi"
```

如果你要验证它是否真的运行在 `Sandbox` 环境里，工程上通常会做这几件事：

- 看 `Pod` 是否被调度到启用了 `Sandbox` 的节点池
- 看 `RuntimeClass` 是否是 `gvisor`
- 结合节点池、命名空间或工作负载标签，确认高风险任务是否真的走了增强隔离路径

到这里，增强型容器路线的特点就比较清楚了：它不追求像 `MicroVM` 那样把每个任务都放进独立内核，而是强调在保留 `Kubernetes` / 容器交付方式的前提下，提高默认安全边界。下一节的 `All-in-One` 则会把问题再往上提一层，重点讨论“多工具、多状态”下的统一工作区交付。

## 六、案例三：AIO Sandbox（All-in-One 沙箱路线代表）

`AIO Sandbox` 的重点不在于发明新的内核隔离原语，而在于把终端、浏览器、文件系统、 `IDE` 、调试入口这些原本分散的能力，收敛到同一个工作区会话里。它解决的主要不是“单点执行安全”问题，而是“多工具协同成本”问题。

在 Agent 和人机协同开发场景里，这种形态特别有吸引力，因为一旦把浏览器、终端、代码工作区拆到多个独立环境中，文件视图、状态同步、调试路径和权限边界都会迅速复杂化。

### 6.1 路线级经典案例：AIO Sandbox

如果要给 `All-in-One` 沙箱找一个更贴近本文主题的经典案例，那就不该再绕到别的平台，而应该直接看 `AIO Sandbox` 本身。它的代表性不在于某个单点隔离技术特别新，而在于它把 `终端` 、 `浏览器` 、 `文件系统` 、 `IDE` 、 `端口转发` 、 `调试入口` 这些研发上下文真正收拢进了同一个工作区。

项目地址：

- `GitHub` ： [github.com/agent-infra/](https://link.zhihu.com/?target=https%3A//github.com/agent-infra/sandbox)

`AIO Sandbox` 的价值，恰恰体现在这种“整体验证环境”的交付方式上：

- 对 `Agent` 来说，多个工具共享同一份工作区，不需要反复做状态同步；
- 对人机协同开发来说，浏览器操作、命令执行、代码修改和结果查看都在同一个会话里完成；
- 对平台侧来说，更容易做统一的 `权限控制` 、 `资源限制` 、 `审计` 和 `回收` 。

所以它更适合作为 `All-in-One` 路线的直接代表： `它不是更轻的 VM，也不是更安全的容器，而是一种把研发上下文整体封装起来的工程产品形态。`

### 6.2 为什么这种范式会流行

复杂 `Agent` 往往需要多工具协同，如果拆成多个独立容器 / 服务，问题会变成：

- 文件视图不一致；
- 调试链路断裂；
- 权限模型复杂化；
- 状态迁移成本高。

`All-in-One` 的好处是把“协同复杂度”转成“单沙箱管理复杂度”，对开发体验非常友好。

### 6.3 示例：AIO 工作区（示意）

```
version: "3.8"
services:
  sandbox:
    container_name: aio-sandbox
    image: ghcr.io/agent-infra/sandbox:latest
    ports:
      - "8080:8080"
    volumes:
      - ./workspace:/home/gem/workspace
    security_opt:
      - seccomp:unconfined
    shm_size: "2gb"
    environment:
      WORKSPACE: /home/gem/workspace
      TZ: Asia/Shanghai
```

这类架构的重点不是“把所有东西塞一起”，而是确保：

- 权限最小化；
- 会话可追踪；
- 失控时可快速整体回收。

也正因为 `All-in-One` 把问题从“单点执行隔离”进一步推进到了“统一工作区交付”，文章最后就需要回到一个总问题：当安全、性能和协同体验同时出现时，团队到底该如何组合这些路线。

## 七、总结

如果把全文压缩成一句话，那么核心结论其实很明确： `你选择的不是某个时髦名词，而是一条围绕风险、性能和交付方式做取舍的工程路线。`

先讨论了为什么 `Agent` 场景会天然放大隔离问题；到了又把 `传统容器` 、 `增强型容器` 、 `MicroVM` 、 `All-in-One` 这几类方案拆开来看，顺着 `安全边界` 、 `启动弹性` 、 `工程体验` 三个维度建立了一个基础认知模型；再往后， `E2B` 、 `Modal` 、 `GKE Sandbox` 、 `AIO Sandbox` 这几个案例，则把抽象路线落到了更具体的工程现实里。

所以真正做选型时，建议按下面这个顺序判断：

- 先看 `威胁模型` ：你面对的是内部任务，还是公网多租户和不可信代码；
- 再看 `执行形态` ：你要的是一次函数执行，还是长会话、多工具协同；
- 最后看 `工程约束` ：你更在意安全边界、成本密度，还是开发和运维体验。

这样再回头看三条主要路线，边界就会清楚很多：

- 如果面对 `公网多租户` 、 `高风险代码执行` 、 `低容忍逃逸风险` ，优先看 `MicroVM` ；
- 如果希望保留 `Kubernetes` / 容器交付方式，同时提高默认隔离水位，优先看 `增强型容器` ；
- 如果核心痛点是 `浏览器 + 终端 + IDE + 文件系统` 的协同交付，而不是单次执行性能，优先看 `All-in-One` 。

更现实的情况是，成熟团队通常不会“全站统一一种沙箱”，而是按风险和工作流分层：

- 高风险执行走更强隔离层；
- 内部受控任务走成本更优的容器层；
- 人机协同研发流程走统一工作区层。

因此，不是“哪种技术路线最先进”，而是建立一套分层执行体系： `先定威胁模型，再定隔离层级，最后再定交付形态。`

能跑起来只是第一步；能 `可控地跑` 、 `可审计地跑` 、 `可回收地跑` ，才是 `Agent` 基础设施真正的门槛。

## 博文部分内容参考

© 文中涉及参考链接内容版权归原作者所有，如有侵权请告知:)

---

- `Firecracker` ： [Firecracker](https://link.zhihu.com/?target=https%3A//firecracker-microvm.github.io/)
- `gVisor` ： [gvisor.dev/](https://link.zhihu.com/?target=https%3A//gvisor.dev/)
- `Kata Containers` ： [github.com/kata-contain](https://link.zhihu.com/?target=https%3A//github.com/kata-containers/kata-containers)
- `E2B Docs` ： [e2b.dev/docs](https://link.zhihu.com/?target=https%3A//e2b.dev/docs)
- `Modal Sandbox Guide` ： [modal.com/docs/guide/sa](https://link.zhihu.com/?target=https%3A//modal.com/docs/guide/sandbox)
- `Modal Sandbox Reference` ： [modal.com/docs/referenc](https://link.zhihu.com/?target=https%3A//modal.com/docs/reference/modal.Sandbox)
- `GKE Sandbox` ： [cloud.google.com/kubern](https://link.zhihu.com/?target=https%3A//cloud.google.com/kubernetes-engine/docs/concepts/sandbox-pods)
- `AIO Sandbox` ： [github.com/agent-infra/](https://link.zhihu.com/?target=https%3A//github.com/agent-infra/sandbox)
- `Vercel Sandbox` ： [vercel.com/docs/vercel-](https://link.zhihu.com/?target=https%3A//vercel.com/docs/vercel-sandbox)
- `Microsandbox` ： [github.com/microsandbox](https://link.zhihu.com/?target=https%3A//github.com/microsandbox/microsandbox)
- `Microsandbox Docs` ： [docs.microsandbox.dev/](https://link.zhihu.com/?target=https%3A//docs.microsandbox.dev/)
- `CodeSandbox: Cloning microVMs using userfaultfd` ： [codesandbox.io/blog/clo](https://link.zhihu.com/?target=https%3A//codesandbox.io/blog/cloning-microvms-using-userfaultfd/)
- `AWS Lambda Features` ： [aws.amazon.com/lambda/f](https://link.zhihu.com/?target=https%3A//aws.amazon.com/lambda/features/)

---
