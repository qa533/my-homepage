\# 个人主页 Docker 部署实践



\## 一、项目说明



用纯 HTML 写一个个人简介页，练习 Docker 的完整流程：写 Dockerfile 把静态页面打包成镜像并运行，再用 Docker Compose 编排 web 与 proxy 两个容器，由 proxy 做反向代理对外提供服务。



\- 页面：`index.html`（静态 HTML，无样式无脚本）

\- 基础镜像：`nginx:1.27-alpine`

\- 对外端口：`12345`



> 说明：作业要求访问 `http://localhost:123456`，但 TCP 端口合法范围是 0–65535，`123456` 无法映射，Docker 会直接报错。因此统一使用 `12345` 作为宿主机端口。



\## 二、目录结构



```

my-homepage/

├── index.html           个人主页

├── Dockerfile           单容器镜像定义

├── docker-compose.yml   两容器编排

├── proxy/

│   └── nginx.conf       反向代理配置

├── screenshot.png       运行截图

└── README.md

```



\## 三、运行方式



\### 方式一：单容器



```bash

docker build -t mypage:v1 .

docker run -d --name mypage -p 12345:80 mypage:v1

```



浏览器访问 <http://localhost:12345>



\### 方式二：Compose 两容器



```bash

docker compose up -d --build

docker compose ps

```



浏览器同样访问 <http://localhost:12345>，请求先到 proxy 容器，再由它转发给 web 容器。



停止并清理：



```bash

docker compose down

```



\## 四、Dockerfile 逐行说明



```dockerfile

FROM nginx:1.27-alpine

WORKDIR /usr/share/nginx/html

COPY index.html .

EXPOSE 80

```



| 行 | 作用 |

|---|---|

| `FROM nginx:1.27-alpine` | 指定基础镜像。固定在 `1.27` 这个版本并选用 alpine 变体，保证构建结果可复现、镜像体积小 |

| `WORKDIR /usr/share/nginx/html` | 设置容器内的工作目录。该目录是 nginx 官方镜像默认的站点根目录，不存在时会自动创建；设定后，后面 `COPY` 的目标可以用相对路径 `.` |

| `COPY index.html .` | 把构建上下文（即 `docker build` 最后那个 `.` 所指的当前目录）里的 `index.html` 复制到容器的工作目录，最终落到 `/usr/share/nginx/html/index.html` |

| `EXPOSE 80` | 声明容器内的服务监听 80 端口。\*\*它只是元数据/说明，并不会真的向外发布端口\*\* |



没有写 `CMD`：`nginx:1.27-alpine` 镜像本身已带默认启动命令 `nginx -g "daemon off;"`，不覆盖即可。这里特别说明一下 `daemon off;` 的作用：容器的主进程一旦退出，容器就结束；而 nginx 默认会转成后台进程、让前台进程退出，导致容器启动后立刻处于 Exited 状态。`daemon off;` 让 nginx 留在前台，容器才能持续运行。



\## 五、单容器思考题



\*\*1. 为什么选 nginx 作为基础镜像？页面文件应该放进容器里的哪个目录？\*\*



nginx 是成熟的静态文件服务器，官方镜像维护规范、体积小，不需要自己装 Web 服务，开箱即用。页面应放进 `/usr/share/nginx/html`，这是官方镜像默认 `root` 指向的站点根目录，放进去浏览器直接就能访问到。



\*\*2. `EXPOSE` 声明的端口，和运行时把端口映射到宿主机，有什么区别？\*\*



\- `EXPOSE 80` 只是写在镜像里的\*\*声明\*\*，告诉使用者“这个容器内部在 80 端口提供服务”，它不会让宿主机能访问。

\- `docker run -p 12345:80` 才真正建立\*\*端口映射\*\*，把宿主机的 12345 转发到容器的 80，外部浏览器才能连上。



实际验证：只写 `EXPOSE` 时浏览器访问不到；加上 `-p` 之后 `docker ps` 的 PORTS 列出现 `0.0.0.0:12345->80/tcp`，页面才可以打开。



\*\*3. 修改页面后为什么要重新构建镜像？只重启容器行不行？\*\*



不行。`COPY` 指令在\*\*构建阶段\*\*就已经把 `index.html` 写进了镜像层，容器启动时用的是镜像里的那份副本，和你电脑上的源文件已经没有任何联系。所以只重启容器，看到的还是旧页面。



实测重建时可以看到：内容未变时该层显示 `CACHED` 被复用；改了 `index.html` 后再 `docker build`，`COPY` 这一层就会重新执行。



如果不想每次重建，可以在运行容器时用 `-v` 把本地目录挂载进容器覆盖掉镜像里的文件，适合开发调试；但作业要求的是构建镜像，所以采用重建的方式。



\*\*4. `ENV` 是什么？如何指定环境变量？什么情况下需要设置？\*\*



`ENV` 用于在镜像中设置环境变量，写在 Dockerfile 里，构建时就生效并固化进镜像，容器运行时能读到。



```dockerfile

ENV TZ=Asia/Shanghai

ENV APP\_ENV=production

```



也可以在运行时覆盖：`docker run -e APP\_ENV=dev ...`。



需要设置的典型场景：凡是“不该硬编码、可能随部署环境变化”的配置都应改成环境变量，例如时区、运行模式（开发/生产）、服务端口、外部依赖地址（数据库连接串）等。这样同一个镜像可以在不同环境复用，不必为每个环境重新构建。



\## 六、镜像仓库、命名空间与版本的选择



\*\*选定：`docker.io/library/nginx:1.27-alpine`\*\*



\- \*\*仓库\*\*：Docker Hub（`docker.io`），公共镜像最常用的分发中心，无需额外配置即可拉取。

\- \*\*命名空间\*\*：`library` 是 Docker 官方镜像的命名空间，由 Docker 官方维护，可信度和更新频率都优于第三方构建。

\- \*\*版本\*\*：`1.27-alpine`，固定小版本 + alpine 变体，不使用浮动的 `latest`。



\*\*`nginx:1.27-alpine` 和 `nginx:latest` 的区别\*\*



`latest` 是一个浮动的标签，指向当前最新的稳定版本，官方一发新版它就会跟着变。同一份 Dockerfile 在不同时间构建，可能拿到不同版本的 nginx，结果不可复现，出问题时也很难定位。固定 `1.27` 则保证任何人、任何时候构建出来的环境一致。



\*\*`alpine` / `slim` / `bookworm` 这些后缀的含义\*\*



它们都表示基础镜像所基于的底层系统，体积和兼容性不同：



\- `alpine`：基于 Alpine Linux，用 musl 和 busybox，体积最小（本项目约 20MB），启动快；极少数依赖 glibc 的二进制可能不兼容。

\- `slim`：基于 Debian 的精简版，去掉了文档、编译器等非运行必需内容，体积居中，兼容性好。

\- `bookworm`：完整的 Debian 12（代号 bookworm）基础镜像，体积最大，兼容性最好，适合需要装较多系统依赖的场景。



纯静态页面用 `alpine` 足够，所以选它。



\*\*`library/nginx` 和 `bitnami/nginx` 的区别\*\*



两者是不同的\*\*命名空间\*\*，代表不同的维护方和构建方式：



\- `library/nginx`：Docker 官方镜像。配置路径为标准 `/etc/nginx/`，网站目录 `/usr/share/nginx/html`，默认以 root 启动，文档和示例最通用。

\- `bitnami/nginx`：Bitnami 构建的镜像，面向企业/生产环境。默认以非 root 用户运行、目录结构（如 `/opt/bitnami/nginx`）和配置位置与官方不同，通常还支持通过环境变量调整行为。



本作业要求写清标准配置文件的挂载路径，用官方 `library/nginx` 最直接，资料也最多。



\## 七、Compose 两服务与网络



```yaml

services:

&#x20; web:

&#x20;   build: .

&#x20;   expose:

&#x20;     - "80"

&#x20; proxy:

&#x20;   image: nginx:1.27-alpine

&#x20;   ports:

&#x20;     - "12345:80"

&#x20;   volumes:

&#x20;     - ./proxy/nginx.conf:/etc/nginx/conf.d/default.conf:ro

&#x20;   depends\_on:

&#x20;     - web

```



`proxy/nginx.conf`：



```nginx

server {

&#x20;   listen 80;

&#x20;   location / {

&#x20;       proxy\_pass http://web:80;

&#x20;   }

}

```



\*\*1. docker-compose 是什么？和手动起单个容器相比有什么好处？\*\*



Compose 是用一个 YAML 文件声明多个容器及其关系（镜像、端口、挂载、依赖、网络）的编排工具。手动 `docker run` 需要一条条敲命令、手动创建网络、手动指定容器间连接；Compose 只需 `docker compose up -d` 就能一次起齐，配置可版本化保存，换台机器照样一条命令复现。`docker compose down` 也能一次性清理容器和网络。



\*\*2. 怎么定义两个服务？哪个需要发布端口？\*\*



在 `services` 下并列写 `web` 和 `proxy` 两个键即可，每个服务各自声明 `build`/`image`、端口、挂载。



\*\*只有 proxy 需要发布端口\*\*（`ports: 12345:80`），因为它是唯一对外的入口；web 只用 `expose: 80`，仅在容器网络内可见。



\*\*3. proxy 如何用服务名访问 web？为什么 web 不需要发布端口？\*\*



`proxy\_pass http://web:80;` 里的 `web` 是 Compose 中的\*\*服务名\*\*，不是域名。Docker 内置 DNS 会把服务名解析成对应容器的 IP，所以直接写服务名就能访问，不用关心容器 IP 会变。



web 不需要发布端口，因为容器之间的通信走的是 Docker 内部网络，不经过宿主机端口映射。加了 `ports` 反而会把服务直接暴露到宿主机，失去“只能经 proxy 访问”的结构。



\*\*4. 两个容器默认在什么网络里？服务名是怎么解析成 IP 的？\*\*



Compose 会为该项目自动创建一个默认网络，命名为 `<项目目录名>\_default`（本项目是 `my-homepage\_default`），两个服务自动接入同一网络。



解析由 Docker 内置 DNS（监听 `127.0.0.11`）完成，每个容器启动时以\*\*服务名\*\*注册。实测：



```bash

docker exec my-homepage-proxy-1 nslookup web

```



返回 `Server: 127.0.0.11` 以及 web 容器的内网 IP，说明服务名确实被解析成了容器 IP。



\*\*5. `depends\_on` 能保证 web 已经准备好接收请求吗？\*\*



不能。`depends\_on` 只保证\*\*启动顺序\*\*——先启动 web 容器，再启动 proxy 容器，它不等待 web 内部的服务真正就绪。



如果需要“等 web 真正可用后再启动 proxy”，要给 web 配置 `healthcheck`，并在 proxy 上写 `depends\_on: web: condition: service\_healthy`。



对 nginx 这种启动极快的服务，实际影响很小；但若是数据库之类启动慢的服务，就可能出现 proxy 先启动、转发时后端还没准备好的情况（表现为 502）。



\## 八、运行截图



单容器运行效果：



!\[运行截图](screenshot.png)



Compose 两容器运行状态：



```bash

$ docker compose ps

NAME                  IMAGE               SERVICE   STATUS    PORTS

my-homepage-proxy-1   nginx:1.27-alpine   proxy     Up        0.0.0.0:12345->80/tcp

my-homepage-web-1     my-homepage-web     web       Up        80/tcp

```



可见只有 proxy 发布了宿主机端口，web 仅在容器网络内提供 80 端口。



