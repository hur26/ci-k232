# 双屿公共 CI/CD 壳仓库

本仓库只保存通用 GitHub Actions 工作流和发布脚本，不保存双屿业务源代码。业务仓库通过 `repository_dispatch` 发送源仓库、目标分支和完整提交 SHA，壳仓库按这个 SHA 在临时 Runner 中拉取私有代码，完成四端检查、构建和受保护环境发布。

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

生产发布使用 GitHub Environment `production`。普通检查作业只使用读取私有仓库和回写检查状态所需的最小凭据，不接触生产 SSH 凭据。生产 SSH 凭据只绑定到受保护的 `production` Environment。

## 工作流

`.github/workflows/shuangyu.yml` 会在 Ubuntu、Windows 和 Android 构建环境分别执行治理检查、服务端测试、Web 构建、Electron 安装包构建、小程序测试和 Android Release 构建。源代码和构建目录只存在于临时 Runner 工作区，工作流不把业务源码、构建目录、安装包、APK 或源代码缓存上传到公开壳仓库。普通检查作业没有默认的 `GITHUB_TOKEN` 权限，checkout 也不会把读取凭据持久化到业务仓库的 Git 配置中。只有来自私有业务仓库 `master` 推送且全部检查通过的 `shuangyu-master-release` 事件才会进入生产发布步骤。

公开壳仓库本身不会保存双屿源码。运行期间，GitHub 临时 Runner 仍会读取并执行指定提交中的构建脚本，因此只有受信任的提交才能进入完整构建流程。若构建脚本本身包含恶意外传逻辑，任何能执行该脚本的 CI 环境都可能被利用，绝对避免这类风险需要隔离构建机和网络出口控制。
