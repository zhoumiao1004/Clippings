刚接触 Docker 时，经常会看到项目中有这样的文件：

```
FROM node:22 AS builder

WORKDIR /app

RUN npm install -g corepack@0.34.5 \
 && corepack enable \
 && corepack prepare pnpm@12.21.0 --activate

COPY frontend/ ./

RUN pnpm install --frozen-lockfile \
    && pnpm run build

FROM nginx:1.29

USER root

ENV TZ=Asia/Shanghai

COPY --from=builder /app/dist /usr/share/nginx/html

COPY deploy/nginx/default.conf /etc/nginx/conf.d/default.conf

RUN mkdir -p /var/log/nginx/ && chmod 777 /usr/share/nginx/ -R

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

这个文件就是 Dockerfile。

第一次看到它，可能会产生几个疑问：

- Dockerfile 是给谁用的？是给 Docker 容器用的吗？
- 为什么要把宿主机上的前端代码复制到容器里面？
- 为什么一个 Dockerfile 里面有两个 FROM？
- 为什么前面使用 Node.js，后面又使用 Nginx？
- Dockerfile 执行完之后，究竟产生了什么？

理解这些问题之前，需要先搞清楚 Docker 的几个基本概念。

## 一、Dockerfile 是给谁用的？

先说结论：

**Dockerfile 是给 Docker 构建系统使用的，它是一份构建 Docker [镜像](https://zhida.zhihu.com/search?content_id=287815721&content_type=Article&match_order=1&q=%E9%95%9C%E5%83%8F&zhida_source=entity) 的说明书。**

它本身不会运行，也不是一个需要部署到服务器上的程序。

可以先看一下前端项目的目录结构：

```
project/
├── frontend/
│   ├── package.json
│   ├── pnpm-lock.yaml
│   ├── src/
│   ├── public/
│   └── ...
│
└── deploy/
    ├── Dockerfile.frontend
    └── nginx/
        └── default.conf
```

其中：

- frontend：前端项目源代码。
- Dockerfile.frontend：告诉 Docker 如何构建前端镜像。
- default.conf：Nginx 的配置文件。

假设我们执行下面这条命令：

```
docker build -f deploy/Dockerfile.frontend -t frontend:local .
```

这条命令告诉 Docker：

1. 使用 `deploy/Dockerfile.frontend` 作为构建说明书。
2. 使用当前项目根目录作为构建上下文。
3. 按照 Dockerfile 中的指令执行构建。
4. 最终生成一个名为 `frontend:local` 的 Docker 镜像。

这里有一个容易混淆的地方：

Dockerfile 和 docker build 不是一回事。

- Dockerfile：定义构建步骤。
- docker build：真正触发构建过程的命令。

可以把它们类比成：

- Dockerfile 是菜谱。
- [Docker Engine](https://zhida.zhihu.com/search?content_id=287815721&content_type=Article&match_order=1&q=Docker+Engine&zhida_source=entity) 是按照菜谱做菜的人。
- docker build 是开始做菜的指令。
- 最终生成的镜像就是做好的成品。

因此，Dockerfile 主要服务于镜像构建过程，而不是直接交给浏览器或者前端项目使用。

## 二、宿主机、镜像和容器之间是什么关系？

理解 Docker 最重要的就是搞清楚这三个概念。

### 1\. 宿主机（Host）

宿主机就是运行 Docker 的那台机器。

例如：

- 你自己的 Windows 电脑。
- 公司用于构建项目的 Linux 服务器。
- 部署前端服务的云服务器。

宿主机上存放着项目源代码，也运行着 Docker 引擎。

例如：

```
宿主机
│
├── project/
│   ├── frontend/
│   └── deploy/
│
└── Docker Engine
```

我们执行 `docker build` ，就是让宿主机上的 Docker 构建系统开始工作。

### 2\. 镜像（Image）

镜像可以理解为一个已经准备好的运行环境模板。

它包含运行程序所需要的文件、依赖、配置和启动指令等。

例如：

```
node:22
nginx:1.29
```

它们都是现成的 Docker 镜像。

在我们的例子中，最终构建出来的 `frontend:local` 也是一个镜像。

它里面包含：

- Nginx。
- 前端编译后的 dist 文件。
- Nginx 配置文件。
- 容器启动时执行的命令。

注意：镜像本身不是正在运行的程序，而是用来创建容器的模板。

### 3\. 容器（Container）

容器就是镜像运行起来之后的实例。

例如：

```
docker run -d -p 8080:80 frontend:local
```

这条命令会基于 `frontend:local` 镜像创建并启动一个容器。

容器启动后，Nginx 就会运行起来，对外提供 HTTP 服务。

用户访问：

```
http://localhost:8080
```

就可以访问 Nginx 提供的前端页面。

### 4\. 三者之间的完整关系

把这三个概念放在一起：

```
宿主机
┌──────────────────────┐
│                      │
│  项目源代码            │
│  frontend/           │
│                      │
│  Docker Engine       │
│       │              │
│       │ docker build │
│       ▼              │
│  ┌───────────────┐   │
│  │ Docker Image  │   │
│  │ frontend:local│   │
│  └───────┬───────┘   │
│          │           │
│          │ docker run│
│          ▼           │
│  ┌───────────────┐   │
│  │   Container   │   │
│  │   Nginx       │   │
│  └───────────────┘   │
│                      │
└──────────────────────┘
```

整个过程可以总结成：

1. 宿主机存放源代码，并通过 Docker Engine 发起构建。
2. Docker 根据 Dockerfile 构建出镜像。
3. Docker 根据镜像创建容器。
4. 容器启动后，真正运行 Nginx 并提供服务。

这里还有一个容易误解的地方：

**不是一个空容器先启动，然后自己读取 Dockerfile。**

实际是 Docker 构建系统读取 Dockerfile，按照指令创建构建环境、执行命令，最终生成镜像。

构建过程中可能会使用临时容器或隔离的构建环境，但它们和最终部署运行的容器不是一回事。

## 三、逐句通俗解释 Dockerfile

理解了上面的概念，再看 Dockerfile 就容易多了。

这个 Dockerfile 实际上做了两件事：

1. 使用 Node.js 环境编译前端代码。
2. 使用 Nginx 环境部署编译后的静态文件。

这就是 Docker 的 [多阶段构建](https://zhida.zhihu.com/search?content_id=287815721&content_type=Article&match_order=1&q=%E5%A4%9A%E9%98%B6%E6%AE%B5%E6%9E%84%E5%BB%BA&zhida_source=entity) （Multi-stage Build）。

### 1\. FROM：指定基础镜像

```
FROM node:22 AS builder
```

意思是：

使用 Node.js 22 镜像作为当前构建阶段的基础环境，并将这个阶段命名为 builder。

可以理解为：

我要准备一个已经安装好 Node.js 22 的 Linux 环境，用来编译前端代码。

这里有两个知识点：

**FROM**

指定当前构建阶段使用哪个基础镜像。

**AS builder**

给当前阶段起一个名字，后面可以通过这个名字引用它。

### 2\. WORKDIR：指定工作目录

```
WORKDIR /app
```

意思是：

在当前构建环境中使用 `/app` 作为工作目录。

后面执行的命令，默认都会在这个目录下执行。

可以简单理解成：

```
cd /app
```

### 3\. RUN：安装 Corepack 和 pnpm

```
RUN npm install -g corepack@0.34.5 \
 && corepack enable \
 && corepack prepare pnpm@12.21.0 --activate
```

这里执行了三个命令。

第一个：

```
npm install -g corepack@0.34.5
```

全局安装 Corepack。

Corepack 是 Node.js 生态中用于管理 pnpm、yarn 等包管理器版本的工具。

第二个：

```
corepack enable
```

启用 Corepack。

第三个：

```
corepack prepare pnpm@12.21.0 --activate
```

准备并激活指定版本的 pnpm。

为什么要这样做？

因为不同项目可能使用不同版本的 pnpm。

为了保证本地开发环境和 Docker 构建环境尽量一致，需要明确指定 pnpm 版本。

### 4\. COPY：把宿主机上的前端代码复制到构建环境

```
COPY frontend/ ./
```

这一步非常重要。

COPY 的作用是把文件从构建上下文复制到当前构建镜像的文件系统中。

例如，宿主机上的项目结构：

```
project/
└── frontend/
    ├── package.json
    ├── pnpm-lock.yaml
    ├── src/
    ├── public/
    └── eslint-plugin-design/
```

复制之后，构建环境中的目录变成：

```
/app/
├── package.json
├── pnpm-lock.yaml
├── src/
├── public/
└── eslint-plugin-design/
```

为什么需要复制？

因为 Docker 构建环境和宿主机是隔离的，构建环境不能默认直接使用宿主机上的项目文件。

所以需要先把项目文件复制进去，才能在里面执行 pnpm install 和 pnpm run build。

这里还存在一个细节：

为什么不只复制 package.json 和 pnpm-lock.yaml？

因为项目可能存在本地依赖，例如：

```
{
  "dependencies": {
    "eslint-plugin-design": "file:./eslint-plugin-design"
  }
}
```

这里的 `file:./eslint-plugin-design` 表示依赖来自项目内部的本地目录。

如果只复制 package.json 和 lock 文件，没有复制这个目录，安装依赖时就会失败。

因此，这里选择复制整个 frontend 目录。

### 5\. RUN：安装依赖并编译前端代码

```
RUN pnpm install --frozen-lockfile \
    && pnpm run build
```

这段代码执行了两个操作。

第一个：

```
pnpm install --frozen-lockfile
```

安装项目依赖。

其中 `--frozen-lockfile` 表示严格按照 pnpm-lock.yaml 安装依赖，不允许安装过程自动修改 lock 文件。

如果 package.json 和 lock 文件不一致，安装就会失败。

这样可以保证构建环境中的依赖版本更加稳定。

第二个：

```
pnpm run build
```

执行 package.json 中定义的 build 脚本。

例如：

```
{
  "scripts": {
    "build": "vite build"
  }
}
```

最终 Vite 会把 Vue、TypeScript、CSS 等源代码编译成浏览器可以使用的静态文件。

输出目录通常是：

```
/app/dist/
├── index.html
└── assets/
    ├── index-xxx.js
    └── index-xxx.css
```

到这里，前端代码已经编译完成。

注意：这个阶段使用 Node.js 的主要目的是构建，而不是运行最终的前端服务。

### 6\. 第二个 FROM：切换到 Nginx 镜像

```
FROM nginx:1.29
```

这里是整个 Dockerfile 最值得理解的地方。

一个 Dockerfile 可以有多个 FROM，每个 FROM 都会开启一个新的构建阶段。

前面：

```
FROM node:22 AS builder
```

使用 Node.js 环境编译前端。

现在：

```
FROM nginx:1.29
```

切换到 Nginx 环境，准备运行前端服务。

为什么需要 Nginx？

因为前端项目编译完成之后，dist 目录本质上就是一堆静态文件：

- HTML
- JavaScript
- CSS
- 图片
- 字体

这些文件不需要 Node.js 就可以对外提供访问。

Nginx 可以通过 HTTP 请求把这些静态文件返回给浏览器。

因此，最终运行环境只需要 Nginx，不需要完整的 Node.js 开发环境。

### 7\. USER：指定执行用户

```
USER root
```

表示后续 Dockerfile 指令默认使用 root 用户执行。

这里主要是为了后面创建目录、修改文件权限等操作。

### 8\. ENV：设置环境变量

```
ENV TZ=Asia/Shanghai
```

设置容器中的时区环境变量。

这里指定使用上海时区。

主要影响容器内程序对本地时间的处理，例如日志时间。

### 9\. COPY --from：从前一个阶段复制编译产物

```
COPY --from=builder /app/dist /usr/share/nginx/html
```

这是多阶段构建的核心。

前面我们使用 Node.js 编译出了：

```
/app/dist/
```

现在需要把这些编译好的文件交给 Nginx。

这条命令的意思是：

从名为 builder 的构建阶段中，找到 `/app/dist` 目录，把它复制到当前 Nginx 镜像的 `/usr/share/nginx/html` 目录。

最终 Nginx 中的目录结构大概是：

```
/usr/share/nginx/html/
├── index.html
└── assets/
    ├── index-xxx.js
    └── index-xxx.css
```

这里有一个非常重要的细节：

为什么不直接把整个 Node.js 构建环境复制过来？

因为 Nginx 运行前端只需要编译后的静态文件，不需要：

- Node.js。
- pnpm。
- node\_modules。
- Vue 源代码。

所以只复制 dist 就够了。

这就是多阶段构建的价值：

**构建环境和运行环境分离，减少最终镜像中不必要的依赖和文件。**

### 10\. COPY：复制 Nginx 配置文件

```
COPY deploy/nginx/default.conf /etc/nginx/conf.d/default.conf
```

把项目中的 Nginx 配置文件复制到 Nginx 默认配置目录。

这个配置文件决定了 Nginx 如何处理 HTTP 请求。

例如：

```
server {
    listen 80;

    root /usr/share/nginx/html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

其中：

```
listen 80;
```

表示监听 80 端口。

```
root /usr/share/nginx/html;
```

表示静态文件存放目录。

```
try_files $uri $uri/ /index.html;
```

表示如果找不到对应的文件，就返回 index.html。

为什么需要这个配置？

假设 Vue Router 使用 history 模式，用户直接访问：

```
http://example.com/user/profile
```

Nginx 会尝试查找 `/user/profile` 对应的物理文件。

但实际上这个路由是 Vue Router 管理的，并不存在对应的物理文件。

因此需要通过 `try_files` 回退到 index.html，让前端路由接管请求。

### 11\. RUN：创建目录并设置权限

```
RUN mkdir -p /var/log/nginx/ && chmod 777 /usr/share/nginx/ -R
```

这里执行了两个操作。

第一个：

```
mkdir -p /var/log/nginx/
```

创建 Nginx 日志目录。

第二个：

```
chmod 777 /usr/share/nginx/ -R
```

递归修改 `/usr/share/nginx/` 目录及其内部文件的权限。

`777` 表示所有用户都拥有读、写、执行权限。

这里需要注意，777 权限比较宽松，生产环境应该根据实际运行用户评估是否有必要使用这么大的权限，尽量遵循最小权限原则。

### 12\. EXPOSE：声明容器使用的端口

```
EXPOSE 80
```

表示声明当前容器预期通过 80 端口提供服务。

注意：

EXPOSE 并不会自动把宿主机的 80 端口映射到容器的 80 端口。

真正映射端口，需要在运行容器时指定：

```
docker run -d -p 8080:80 frontend:local
```

其中：

- 8080：宿主机端口。
- 80：容器内部端口。

这样访问：

```
http://localhost:8080
```

就可以访问容器中的 Nginx 服务。

expose 是给人看的，对于 docker 没啥用对么

### 13\. CMD：指定容器启动时执行的命令

```
CMD ["nginx", "-g", "daemon off;"]
```

CMD 用于指定容器启动时默认执行的命令。

这里执行的是：

```
nginx -g "daemon off;"
```

意思是启动 Nginx，并让它在前台运行。

为什么要在前台运行？

因为 Docker 容器需要有一个持续运行的主进程。

如果 Nginx 在后台运行，启动命令执行完毕，容器可能就会退出。

所以这里让 Nginx 一直在前台运行，Docker 就可以通过它的进程状态管理容器的生命周期。

## 四、整个 Dockerfile 最终做了什么？

现在回头看整个文件，可以把它分成两个阶段。

**第一阶段：构建前端代码**

```
Node.js 镜像
    ↓
安装 Corepack 和 pnpm
    ↓
复制前端源代码
    ↓
安装项目依赖
    ↓
执行 pnpm run build
    ↓
生成 dist 目录
```

**第二阶段：准备运行环境**

```
Nginx 镜像
    ↓
复制第一阶段的 dist
    ↓
复制 Nginx 配置
    ↓
设置目录权限
    ↓
声明 80 端口
    ↓
指定 Nginx 启动命令
```

最终生成一个只包含 Nginx 和前端静态文件的 Docker 镜像。

可以用一张表总结：

| 阶段 | 使用的环境 | 主要职责 |
| --- | --- | --- |
| 第一阶段 | Node.js | 安装依赖、编译前端 |
| 第二阶段 | Nginx | 托管静态文件、提供 HTTP 服务 |
| 最终产物 | Docker Image | 用于创建运行容器 |

## 五、总结

理解 Dockerfile，最重要的是建立下面这几个概念：

1. **Dockerfile 是构建说明书** ：告诉 Docker 如何准备环境、复制文件、执行命令，最终生成镜像。
2. **宿主机是构建发起者** ：存放项目源代码，并通过 Docker Engine 发起镜像构建。
3. **镜像是运行模板** ：包含程序运行所需要的文件、环境和配置。
4. **容器是镜像的运行实例** ：启动容器之后，里面的 Nginx 才真正开始提供服务。
5. **COPY 是文件传递** ：把宿主机的源代码复制到构建环境，或者把前一阶段的编译产物复制到最终运行环境。
6. **多阶段构建是环境分离** ：Node.js 负责构建，Nginx 负责运行，避免把整个开发环境打包进最终镜像。

最后记住这句话：

**Dockerfile 用来构建镜像，镜像用来创建容器，容器才是真正运行程序的地方。**

理解了这三个概念，再看前端项目中的 Dockerfile，就不会再觉得里面的 FROM、COPY、RUN 是一堆难以理解的命令了。

编辑于 2026-11-18 23:35・北京[嵌入式领域技术如何提升？](https://www.zhihu.com/question/1983839125699305894/answer/1988894895377765804)

[

你好，这里是汉码未来。你已具备了不错的起点和跨界的实践机会。你的迷茫在于，如何在看似重复的工作中找到突破点，让技术深度和薪资水平同步提升。这不是你一个人的困惑，而是当前嵌...

](https://www.zhihu.com/question/1983839125699305894/answer/1988894895377765804)