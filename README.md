# 双屿公共 CI/CD 壳仓库

本仓库只保存通用 GitHub Actions 工作流和发布脚本，不保存双屿业务源代码。业务仓库通过 `repository_dispatch` 发送源仓库、目标分支和完整提交 SHA，壳仓库按这个 SHA 拉取私有代码，完成四端检查、构建、产物归档和受保护环境发布。

## 事件

| 事件 | 用途 |
| --- | --- |
| `shuangyu-pr-check` | Pull Request 检查 |
| `shuangyu-master-release` | `master` 合并后的完整构建和生产发布 |
| `shuangyu-manual` | 受信用户手工指定提交 SHA 检查 |

## 必需 Secrets

| Secret | 用途 |
| --- | --- |
| `SHUANGYU_SOURCE_READ_TOKEN` | 读取私有业务仓库 |
| `SHUANGYU_SOURCE_STATUS_TOKEN` | 回写私有仓库提交状态 |
| `DEPLOY_HOST` | 生产服务器地址 |
| `DEPLOY_USER` | 生产服务器 SSH 用户 |
| `DEPLOY_SSH_KEY` | 生产服务器 SSH 私钥 |
| `DEPLOY_KNOWN_HOSTS` | 生产服务器 SSH 主机指纹 |
| `DEPLOY_PATH` | 服务器上的双屿工作区路径 |

生产发布使用 GitHub Environment `production`。读取私有仓库的凭据不放入普通 Pull Request 可访问的环境中，生产 SSH 凭据只绑定到受保护环境。

## 工作流

`.github/workflows/shuangyu.yml` 会在 Ubuntu、Windows 和 Android 构建环境分别执行治理检查、服务端测试、Web 构建、Electron 安装包构建、小程序测试和 Android Release 构建。只有所有检查通过后，`shuangyu-master-release` 事件才会进入生产发布步骤。
