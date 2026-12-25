# 从包含 Node.js 24 和 npm 的 Debian Bookworm 精简镜像开始。
# AS build 为这个阶段命名，后面的运行阶段可以用 COPY --from=build 取出构建产物。
FROM node:24-bookworm-slim AS build

# 用基础镜像自带的 npm 安装指定版本的 pnpm，供后续构建命令使用。
# 固定 pnpm 版本可以统一锁文件和依赖的处理方式。
RUN npm install --global pnpm@10.34.7

# 设置构建阶段的当前目录，目录不存在时 Docker 会创建它。
# 后续 RUN 在这里执行，COPY 的相对目标路径也从这里开始计算。
WORKDIR /app/server

# 把依赖声明和锁文件从构建上下文复制到 /app/server。
# Compose 的构建上下文是宿主机上的 ./server，所以源路径直接写文件名。
COPY package.json pnpm-lock.yaml ./

# 按 pnpm-lock.yaml 安装依赖，包含编译用的 TypeScript 等开发依赖。
# --frozen-lockfile 要求锁文件和依赖声明一致，否则构建失败。此时还没有复制源码，
# 所以只修改业务代码时，Docker 通常可以复用这一层的依赖安装缓存。
RUN pnpm install --frozen-lockfile

# 复制 TypeScript 编译配置和后端入口，目标目录是 /app/server。
COPY tsconfig.json index.ts ./

# 复制 tools 目录中的后端模块，放到 /app/server/tools，保留源码的相对路径。
COPY tools ./tools

# 执行 package.json 中的 build 脚本，将 TypeScript 编译到 /app/server/dist。
# 脚本启用了 --noEmitOnError，编译报错时不会输出 JavaScript。
RUN pnpm build

# 编译完成后，从构建阶段的 node_modules 中移除 devDependencies。
# 后面复制的是裁剪后的 node_modules，供应用运行时加载生产依赖。
RUN pnpm prune --prod

# 从同一个 Node 基础镜像开启独立的运行阶段，最终镜像由这个阶段生成。
# 构建阶段安装的 pnpm、TypeScript 和复制进去的源码不会随阶段自动带过来。
FROM node:24-bookworm-slim AS runtime

# 给启动后的 Node 进程设置生产环境标记，Express 等库可以据此采用生产环境行为。
ENV NODE_ENV=production

# 设置运行阶段的工作目录。后面的 COPY 目标路径和启动命令都以这里为起点。
WORKDIR /app/server

# 从 build 阶段复制 package.json，保留 Node 运行时可读取的项目和模块配置。
COPY --from=build /app/server/package.json ./package.json

# 复制已经裁剪过的运行依赖。容器启动时可以直接加载这些模块，无需再安装依赖。
COPY --from=build /app/server/node_modules ./node_modules

# 把 dist 里的内容直接放到 /app/server，因此入口在 /app/server/index.js。
# 编译后的 tools 模块也在 /app/server/tools，按相对路径可找到 db 和证书挂载位置。
COPY --from=build /app/server/dist/ ./

# 声明后端使用容器内的 TCP 4004 端口。实际监听由 Node 代码负责。
# Compose 内的 Nginx 直接访问 server:4004；向宿主机发布端口需要另配 ports。
EXPOSE 4004

# 容器启动时直接执行 node index.js，Node 是容器主进程并直接接收停止信号。
# Compose 在运行时提供 JSON 数据和证书挂载，后端启动时会从挂载目录读取证书。
CMD ["node", "index.js"]
