# Lemmy for TerraMaster TOS

Lemmy 是可自托管的联邦化社区与链接讨论平台，支持帖子、评论、投票及跨站联邦互动。

## 应用简介

Lemmy 是一个可在自有 NAS 上运行的容器应用。

- 上游项目：https://join-lemmy.org/
- Docker 镜像：dessalines/lemmy:0.19.21
- 项目仓库：https://github.com/waskevin/tnas-app-lemmy

对外端口 8536 映射为 TOS 端口 10041。完整 Compose 栈包含 Lemmy、Lemmy UI、Pictrs、PostgreSQL 和 Nginx，配置文件按官方 Docker 部署方式挂载；PostgreSQL 与 Pictrs 数据均持久化。

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 0.19.21，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker compose up -d
```

如应用提供 Web UI，请根据上游文档和镜像暴露端口配置 TOS 应用端口映射；不要直接复用系统保留端口。数据目录应映射到 NAS 应用数据目录，以便升级和备份。

## 配置与数据

- `lemmy.hjson` 提供数据库、Pictrs、绑定地址和非 TLS 本地部署配置；正式联邦部署前应按实际域名和 TLS 策略修改 hostname。
- Compose 仅暴露 Nginx 的 10041 端口，不暴露 PostgreSQL 或 Pictrs 管理端口。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Lemmy 上游项目许可证为准。

## 相关链接

- 上游：https://join-lemmy.org/
- 镜像：https://hub.docker.com/r/dessalines/lemmy

## 仓库文件

- README.md：项目说明与双架构部署说明。
- app-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。
- lemmy.hjson：Lemmy 服务配置。
- nginx.conf：API 与 UI 反向代理配置。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
