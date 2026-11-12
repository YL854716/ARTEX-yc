# Security

## 禁止使用 `tomicdd/artex`

部分社区 fork 曾把 `docker-compose.yml` 指向 Docker Hub 镜像 `tomicdd/artex`。
该镜像被曝在登录接口植入未认证 RCE：`captcha` 以 `!` 开头时，在校验密码前通过 `sh -c` 执行命令。

本仓库：

- **不再引用** `tomicdd/artex`
- 默认 **从本仓库源码本地构建**（`artex:local`）
- 登录逻辑仅为用户名 + 密码 + bcrypt（见 `server/auth.go`）

安全运行方式：

1. 源码编译：`go build -tags embedui -o artex ./cmd/artex` 后 `./start.sh`
2. 本地 Docker：先编二进制，再 `docker compose build && docker compose up -d`
3. 可选可信第三方镜像（如 `ruoji6/artex`）——请自行核验

禁止：

```bash
docker pull tomicdd/artex
```
