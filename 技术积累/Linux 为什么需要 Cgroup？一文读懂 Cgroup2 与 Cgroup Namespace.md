在 Linux 中执行这样一条命令：

cat /proc/self/cgroup

有时会看到：

0::/system.slice/sshd.service

有时却只有：

0::/

再打开 /sys/fs/cgroup 目录，还会发现 cpu.max、memory.max 等文件。

这些东西到底是什么？为什么 Linux 有了 Cgroup，还需要 Cgroup2 和 Cgroup Namespace？它们与 Docker、Kubernetes 又有什么关系？

今天，我们不看内核源码，从 Linux 最基本的资源管理问题出发，把这几个概念一次讲明白。

### 01 为什么 Linux 需要 Cgroup？

假设你有一台 Linux 服务器，拥有 8 核 CPU 和 16 GB 内存，上面运行着网站、数据库和后台计算任务。

这些程序运行起来之后，就形成了进程。Linux 会给每个进程分配一个编号，叫作 PID。

所有进程共同使用服务器的资源。但如果数据库不断申请内存，或者后台计算任务占满 CPU，其他业务就可能受到影响。

于是，我们希望制定一些规则：

- 网站服务最多使用 4 GB 内存。
- 数据库最多使用 8 GB 内存。
- 后台任务最多使用两个 CPU 核心的计算额度。  
	但是，一个业务可能包含几十个甚至上百个进程。逐个管理显然不方便。  
	这就像管理一家公司，与其给每个员工单独制定预算，不如直接给整个部门制定预算。  
	于是，Linux 引入了 Cgroup。Cgroup 全称 Control Group，中文叫作控制组。  
	**它的核心思想就是：将进程分组，以组为单位管理资源。**  
	Linux 服务器  
	├── 网站组  
	│ ├── 进程 A、进程 B  
	│ └── 内存上限：4 GB  
	├── 数据库组  
	│ ├── 进程 C  
	│ └── 内存上限：8 GB  
	└── 后台任务组  
	├── 进程 D  
	└── CPU 配额：2 核  
	即使组内的进程创建了新的子进程，新进程默认也会继承父进程所属的 Cgroup。因此，我们不需要反复为新进程设置资源限制。  
	**02 Cgroup 是如何管理资源的？**  
	Cgroup 有两个基本能力：
- Core：负责将进程分组。
- Controller（控制器）：负责管理具体资源。  
	不同的控制器负责不同的事情。

| 控制器 | 管理对象 |
| --- | --- |
| cpu | CPU 时间 |
| memory | 内存 |
| io | 磁盘等块设备读写 |
| pids | 进程和线程数量 |

另外，Cgroup 还可以像公司的组织架构一样，进行多层管理。  
业务部门：内存上限 8 GB  
├── 网站组：上限 6 GB  
└── 数据库组：上限 6 GB  
虽然两个子组各自允许使用 6 GB，但它们加起来仍然受到上级 8 GB 的限制。  
**下级 Cgroup 无法突破上级 Cgroup 的资源限制。**  
那么，我们如何查看这些资源配置呢？Linux 通常将 Cgroup 的管理接口放在：  
/sys/fs/cgroup/  
这里的文件并不是普通的磁盘文件，而是 Linux 内核提供的管理接口，也就是所谓的虚拟文件系统。可以将它理解成 Linux 的资源管理控制面板。  
在 Cgroup v2 启用了相应控制器的子组目录中，可以看到这样的文件：

| 文件 | 含义 |
| --- | --- |
| cgroup.procs | 组内直接包含哪些进程 |
| cpu.max | CPU 配额 |
| memory.max | 内存上限 |
| memory.current | 当前组及其子组的内存使用量 |
| pids.max | 进程和线程数量上限 |

例如，使用 cat 命令读取 memory.max，如果返回：  
536870912  
就表示这个组的内存上限为 512 MiB。通过这些文件，我们可以直接与 Linux 内核的资源管理机制交互。  
**03 为什么有了 Cgroup，还需要 Cgroup2？**  
Cgroup 经历过两代设计：Cgroup v1 和 Cgroup v2。它们最大的区别，在于资源管理的组织方式。  
**Cgroup v1：各管各的**  
假设一家公司的财务、人事、行政部门，各自维护一套组织架构。同一个员工，在不同管理体系中可能属于不同的小组。  
Cgroup v1 就有类似的设计。不同的资源控制器可以拥有各自独立的层级。  
CPU 管理树 内存管理树 磁盘管理树  
├── 网站组 ├── 网站组 ├── 网站组  
└── 数据库组 └── 数据库组 └── 数据库组  
这种设计虽然灵活，但随着系统越来越复杂，管理多套层级的成本也越来越高。  
**Cgroup v2：统一管理**  
第二代 Cgroup 采用了统一的层级结构。  
统一管理树  
├── 网站组  
│ ├── CPU 管理  
│ ├── 内存管理  
│ └── 磁盘管理  
└── 数据库组  
├── CPU 管理  
├── 内存管理  
└── 磁盘管理  
所有 v2 控制器围绕同一棵进程组树工作。相当于公司的所有管理部门，终于使用了同一套组织架构。

| 对比 | Cgroup v1 | Cgroup v2 |
| --- | --- | --- |
| 管理结构 | 可以有多棵树 | 统一为一棵树 |
| CPU 配额 | cpu.cfs\_quota\_us 等 | cpu.max |
| 内存上限 | memory.limit\_in\_bytes | memory.max |
| 管理规则 | 相对复杂 | 更加统一 |

那么，Cgroup2 又是什么？实际上：

- Cgroup v2：第二代资源管理机制。
- cgroup2：对应的文件系统类型名称。
- cgroup2fs：部分 Linux 工具显示的文件系统类型描述。  
	执行下面的命令，可以查看 Cgroup 所在的文件系统类型：  
	stat -fc %T /sys/fs/cgroup  
	如果返回 cgroup2fs，说明该位置使用的是 Cgroup v2 文件系统。  
	**Cgroup2 并不是另一种独立的资源管理技术，而是与 Cgroup v2 对应的文件系统类型。**  
	**04 Cgroup Namespace 又是什么？**  
	要理解 Cgroup Namespace，首先需要理解 Namespace。  
	Namespace 中文叫作命名空间，它可以让不同的进程拥有不同的系统资源视图。  
	例如，PID Namespace 可以让进程拥有不同的进程编号视图，Network Namespace 可以提供独立的网络环境。  
	那么，Cgroup Namespace 隔离的是什么？答案是： **Cgroup 的层级视图。**  
	假设 Linux 中存在这样一棵 Cgroup 树：  
	/  
	└── business  
	├── project-A  
	│ └── worker  
	└── project-B  
	项目 A 的真实 Cgroup 路径为：  
	/business/project-A  
	如果项目 A 中的进程创建了新的 Cgroup Namespace，Linux 就会以它当时所在的 Cgroup 作为新的观察起点。  
	此时，同一棵树便有了两种视角：  
	全局视角 局部视角  
	/  
	└── business  
	└── project-A → /  
	└── worker └── worker  
	这就像一家公司的研发部门，拿到了一张只展示自己内部结构的组织架构图。  
	公司没有消失，部门没有移动，只是观察范围发生了变化。  
	那么，如果项目 A 原本只能使用 2 GB 内存，创建 Namespace 后，这个限制会消失吗？当然不会。  
	真实的资源管理规则依然有效。  
	**Cgroup Namespace 改变的是观察视角，而不是资源限制。**  
	需要注意，真正的访问权限隔离还需要配合文件系统挂载和权限管理等机制。  
	另外，Cgroup Namespace 既支持 Cgroup v1，也支持 Cgroup v2，并不是 v2 独有的功能。  
	**05 终于看懂 /proc/self/cgroup 了**  
	现在回到文章开头的命令：  
	cat /proc/self/cgroup  
	我们先把它拆开来看。

| 内容 | 含义 |
| --- | --- |
| cat | 查看文件内容 |
| /proc | Linux 提供进程及系统信息的目录 |
| self | 正在访问该路径的进程自身 |
| cgroup | 该进程所属的 Cgroup 信息 |

假设执行 cat 的进程编号是 1234，那么：  
/proc/self/cgroup  
就相当于：  
/proc/1234/cgroup  
self 并不是固定编号，而是根据访问者动态变化的。  
如果命令返回：  
0::/business/project-A  
它包含三个字段：

- 0：Cgroup v2 统一层级的标识。
- 中间空白：v2 不再分别列出各层级的控制器名称。
- 最后部分：进程所属 Cgroup 相对于当前 Namespace 根的路径。  
	如果创建了独立的 Cgroup Namespace，就可能看到：  
	0::/  
	这两个结果可能描述的是同一个 Cgroup，只是观察视角不同。所以，看到 0::/，并不意味着进程没有资源限制。  
	**看不到上级，不代表上级不存在。**  
	**06 systemd、Docker 和 Kubernetes 是怎么使用 Cgroup 的？**  
	Cgroup 首先是 Linux 自身的能力，而不是专门为容器设计的技术。  
	**systemd**  
	systemd 是 Linux 中负责启动和管理系统服务的重要组件。  
	执行：  
	systemd-cgls  
	可以查看系统中的 Cgroup 树。例如：  
	/  
	├── system.slice  
	│ ├── sshd.service  
	│ └── nginx.service  
	└── user.slice  
	└── 用户登录会话  
	即使没有安装 Docker，Linux 也可以通过 systemd 管理普通服务的资源使用。  
	**Docker**  
	启动一个容器：  
	docker run --cpus=2 --memory=512m nginx  
	Docker 通过容器运行时配置 Cgroup，实现 CPU 和内存限制，同时可以利用 Cgroup Namespace 提供独立的观察视角。  
	真正执行资源限制的，仍然是 Linux 内核。  
	**Kubernetes**  
	Kubernetes 中同样可以配置资源限制：  
	resources**:**  
	limits**:**  
	cpu**:** "2"  
	memory**:** "512Mi"  
	这些配置最终也会通过节点管理组件和容器运行时落实到 Linux Cgroup。  
	Kubernetes 还利用 Cgroup 的层级结构管理 Pod 和容器。Pod 可以理解为 Kubernetes 中组织一个或多个容器的基本单位。  
	Linux Cgroup  
	└── Kubernetes  
	├── Pod A  
	│ ├── 容器 1  
	│ └── 容器 2  
	└── Pod B  
	└── 容器 3  
	可见，无论是普通 Linux 服务、Docker 容器，还是 Kubernetes 工作负载，底层都可以使用同一套 Linux 资源管理机制。  
	**07 一张图理解所有概念**  
	Linux 内核  
	│  
	┌────────────┴────────────┐  
	│ │  
	Cgroup Namespace  
	资源管理 视图隔离  
	│ │  
	┌────┴────┐ │  
	│ │ │  
	v1 v2 Cgroup Namespace  
	多层级 统一层级 改变观察视角  
	│ │ │  
	└────┬────┘ │  
	│ │  
	└────────────┬────────────┘  
	│  
	上层使用者  
	│  
	┌────────────┼────────────┐  
	systemd Docker Kubernetes  
	如果读完这篇文章，只能记住几句话，那么记住下面这些就够了：  
	**Cgroup：管理一组进程可以使用多少资源。**  
	**Cgroup v2：用统一的层级结构管理资源。**  
	**Cgroup Namespace：改变进程观察 Cgroup 的视角。**  
	**systemd、Docker、Kubernetes：Linux 内核能力的使用者。**  
	很多时候，我们学习 Docker 和 Kubernetes，总是从上层技术往下探索。  
	但当我们真正理解了 Linux 的基础机制之后，再回头看这些技术，就会发现它们并没有想象中那么复杂。  
	**与其从容器认识 Linux，不如从 Linux 重新认识容器。**  
	**参考资料**
- [Linux Kernel：Control Group v2](https://link.zhihu.com/?target=https%3A//docs.kernel.org/admin-guide/cgroup-v2.html)
- [Linux Manual：cgroups(7)](https://link.zhihu.com/?target=https%3A//man7.org/linux/man-pages/man7/cgroups.7.html)
- [Linux Manual：cgroup\_namespaces(7)](https://link.zhihu.com/?target=https%3A//man7.org/linux/man-pages/man7/cgroup_namespaces.7.html)
