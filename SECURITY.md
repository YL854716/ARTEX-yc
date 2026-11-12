# Security

## 不要拉取不可信的预编译镜像

部分社区分发曾把 `docker-compose.yml` 指向来路不明的 Docker Hub 预编译镜像。
其中至少有一种镜像被曝在登录接口植入未认证 RCE：额外字段在校验密码前通过 `sh -c` 执行命令。

本仓库：

- **默认从本仓库源码本地构建**（`artex:local`）
- **不再默认引用**任何第三方预编译 ARTEX 镜像
- 登录逻辑仅为用户名 + 密码 + bcrypt（见 `server/auth.go`），无验证码后门字段

安全运行方式：

1. 源码编译：`go build -tags embedui -o artex ./cmd/artex` 后 `./start.sh`
2. 本地 Docker：先编二进制，再 `docker compose build && docker compose up -d`
3. 若使用第三方镜像，请自行核验构建来源与校验和

禁止：

```bash
docker pull <不可信的第三方 artex 镜像>
docker compose up   # 在 image 仍指向不可信预编译镜像时
```
