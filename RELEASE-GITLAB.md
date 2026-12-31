# 发版

在[个人 GitLab](https://gitlab.anylocate.cc/anylocate/ArcMD/-/pipelines/new) 选择 `main`，设置 `RELEASE_TAG` 为本次版本标签。推送受保护的版本标签也会启动发版。使用同一提交构建。日常推送不发版。

## macOS

在本机分别运行 go run ./tools/ci build darwin/arm64 和 go run ./tools/ci build darwin/amd64，使用本机更新签名密钥。打包、签名和公证均由维护者在自己的 Mac 上完成。

## 下载和发布

从同一条成功的 GitLab 流水线下载 `linux-amd64`、`linux-arm64`、`arch-package`、`windows` 的作业归档。只取各归档中 `release-files/` 目录内的文件，核对版本、提交和架构。加入本机生成的 macOS 成品。将成品原样上传到同一标签的 GitHub Release 草稿，检查校验值后再发布。GitHub Actions 不构建发布包。

## 构建条件

- 在 GitLab 受保护变量中配置 MYGO_UPDATER_PRIVATE_KEY。Windows 需要 Go。发版说明取 CHANGELOG.md 对应版本。
- 归档较大时，作业把成品按 48 MiB 分片保存到本项目 Generic Packages 的 ci-delivery/<作业 ID>。下载作业归档中的 parts.sha256，按序下载并校验各分片，连接后解开 tar.gz。小文件直接保留在作业归档里。
