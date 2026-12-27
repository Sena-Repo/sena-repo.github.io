# 服务端 CLI

`senacli` 是 Sena Repo 服务端的本地维护命令。Docker 镜像内置该命令；裸机安装脚本部署后会将其注册到系统路径。

## 使用方式

Docker 部署：

```bash
docker exec -it sena-repo senacli status --roots
docker exec -it sena-repo senacli scan --scrape missing
docker exec -it sena-repo senacli useradd
```

裸机部署：

```bash
senacli status --roots
senacli scan
senacli useradd --admin
```

Docker 容器内不能直接更新或卸载宿主机服务；`senacli update` / `senacli uninstall` 在容器内只会给出提示。

裸机部署下以普通用户运行 `senacli` 时，会自动通过 `sudo` 重新执行当前命令（密码提示走当前终端，是否免密取决于 sudoers）。非交互环境（管道、脚本、无终端）不会挂起等密码，而是提示改用 `sudo senacli <命令>`，退出码为 2。Docker 容器内一般以 root 运行，不涉及提权。

## 状态与扫描

| 命令 | 说明 |
|------|------|
| `senacli status` | 显示服务状态、服务端版本、数据路径、绑定端口、游戏/版本/标签/用户数量 |
| `senacli status --roots` | 额外显示根目录列表、文件源、路径和批量刮削开关 |
| `senacli scan` | 扫描所有目录 |
| `senacli scan --root-id 1` | 只扫描指定根目录，可重复传入 |
| `senacli scan --scrape missing` | 扫描后补齐缺失元数据 |
| `senacli scan --root-id 1 --scrape missing --sources hikarinagi,vndb_kana` | 只在指定目录扫描成功后，用已启用的指定来源补齐资料 |

刮削模式包括 `none`、`missing`、`overwrite`、`metadata`、`images`。

`--root-id` 同时限制扫描和后续刮削。关闭批量刮削的目录仍可扫描，但不会写入自动刮削的资料。CLI 使用服务端应用凭据，NextMoe 不能与其他来源混用。详见[模式与匹配规则](../features/metadata-scraping#批量刮削)。

## 历史目录条目修复

仅部署者在服务端本机执行（裸机使用 `sudo`，容器由部署者通过 `docker exec` 执行）。此操作没有客户端或 HTTP 接口。

1. 用 `senacli repair-library` 预览旧 ID、版本所属 ID 和保留原因。核对列表后，使用预览输出中的 `senacli repair-library --apply <预览编号>`。证据发生变化时需重新预览。
2. 修复与扫描、恢复互斥。程序先在数据目录的 `backups/library-repair/` 写入并校验未加密 ZIP，包含完整 SQLite 快照和涉及的封面、背景。备份失败会中止，合并失败会回滚事务。
3. 仅处理同库、唯一归属、至少两项作品 ID 一致、发行日期及标题和文件证据相符的无版本目录卡片。手动锁定、存在冲突、证据不足及有散装 EXE 识别记录的条目保留。旧 ID 重定向到原有版本所属卡片，保留版本 ID、下载关联和历史任务。不会操作游戏库或补丁库资源文件。

该 ZIP 是原始快照，不能用普通 `senacli restore` 导入。需要整体回退时，先停服并另存当前数据目录，将快照中的 `sena_repo.db` 和相关图片按目录结构恢复到数据目录；避免混用旧的 SQLite WAL、SHM 和 journal 文件，检查服务用户读写权限后再启动。回退会覆盖快照之后的数据库修改。

## 清库重扫

```bash
senacli clear
senacli clear --scrape missing
```

`clear` 会删除游戏、版本和游戏标签关联，然后重新扫描。目录配置、用户、OpenList 服务器和刮削配置会保留。

## 用户管理

| 命令 | 说明 |
|------|------|
| `senacli users` | 列出用户 |
| `senacli useradd` | 创建用户；没有任何用户时会创建首个管理员 |
| `senacli useradd --admin` | 创建管理员 |
| `senacli username` | 修改用户名 |
| `senacli passwd` | 修改密码 |
| `senacli useradmin --admin` | 授予管理员 |
| `senacli useradmin --user` | 降为普通用户 |
| `senacli userdel` | 删除用户 |

修改用户名、密码或管理员权限会让目标用户现有登录态失效，需要重新登录。

## 备份与恢复

```bash
senacli backup
senacli backup /path/to/backup-dir
senacli backup -o /path/to/backup.zip
senacli backup --json-only
senacli backup --scope library
senacli backup --scope patch
senacli restore sena-backup-20260915-153000.zip
senacli restore sena-backup-20260915-153000.zip -y
```

`backup` / `restore` 用于导出和恢复服务端数据：游戏库与文件源（OpenList）、账号（含 NextMoe 绑定）、补丁规则/类型关键词/补丁库目录、平台分类、扫描与刮削设置（含 NextMoe 模式与 API Key）与自定义分类正则，可选是否包含封面/背景/头像。备份含明文凭据，请妥善保管；备份格式只接受当前版本，旧备份需用当前版本重新导出。`--scope` 支持 `all`（默认）、`library`（仅游戏库与账号）、`patch`（仅补丁规则）。恢复时会依次询问恢复范围、已存在条目如何处理、已有图片如何处理，`-y` 表示全部使用默认值；恢复前会为数据库、补丁索引与设置文件创建安全快照，失败时自动回滚。完整说明见 [备份与恢复](/server/backup)。

## 授权客户端更新服务端

Linux + systemd 标准安装脚本会自动配置客户端更新服务。全新安装时先等待初始化，向导成功创建首个管理员后自动授权；通过 `senacli useradd` 创建首个管理员、首次从备份导入唯一有效管理员时也会完成授权。之后新增的管理员不会继承权限。

旧版服务端先在宿主机手动升级一次。首次配置时，只有一个有效管理员会自动选中；有多个时，交互式安装会列出账号供部署者选择。非交互安装或跳过选择不会替你决定，之后可重跑交互式安装脚本或手动指定账号。已有授权、已失效的绑定和主动撤销（包括撤销最后一个账号）均保留，不会因为升级而重新授权。`senacli update --check` 只检查版本。

仅在需要额外授权、撤销或重新授权时使用以下维护命令（把 `alice` 换成实际的 **Sena Repo 管理员用户名**）：

```bash
sudo senacli update-access grant alice
sudo senacli update-access list
sudo senacli update-access revoke alice
```

安装脚本和 `grant` 会配置 `sena-repo-updater.socket` 和 `sena-repo-updater.service`。更新程序只在收到本机请求时启动，独立于主服务运行。它使用安装时的服务环境和程序目录，不需要客户端传递 SSH、sudo 密码或任意命令。程序目录应归 root 管理，服务账号只需对数据目录有读写权限。Docker 只显示宿主机更新指引。

未获授权的管理员、普通用户和匿名访客不能在客户端执行更新。服务端会核对管理员角色、当前会话和本机授权。修改管理员用户名、密码或第三方绑定后，原授权会失效，需要部署者再次授权。授权名单保存在安装目录，不随游戏库备份转移。

客户端从官方 GitHub Releases 获取已发布的版本，开发版跟随 `dev-release`，不直接安装尚未发布的主分支提交。更新程序重新核对版本、通道与完整提交号；目标已变化、版本过旧、不支持更新协议或安装源为自定义仓库时，停止切换。需要服务器能访问 GitHub API、Git 更新源和必要的 Python 依赖源。

客户端发起更新时，更新器先获取指定提交的文件清单，再批量下载 `server/` 和 `VERSION` 对应的 Git 对象。官方源连续 10 秒没有传输进展或传输过慢时，会尝试已配置的镜像。单个来源的传输限时 60 秒。需要支持部分克隆的 Git 和更新源。

开始前请等待扫描、刮削和备份恢复结束。下载和准备依赖时仍可写入；如果此时启动了扫描等冲突任务，更新器会在备份前停止本次更新。下载失败不会创建新备份。备份与切换程序时暂停写入，重启时短暂断开。安装目录需有空间存放备份和新程序，备份后应至少留出 1 GiB。程序会校验数据库、配置、封面、背景与头像快照。新版本启动后会核实 `/api/health` 返回的实际版本；失败时尝试恢复之前的程序、数据库和配置并重新启动。

私有快照位于安装目录的 `update-backups/<任务号>/`，默认 `/opt/sena-repo/update-backups/`，包含原始数据库和敏感配置，仅供部署者在本机恢复，不能通过普通 `senacli restore` 导入。确认升级稳定后可由部署者按需整理旧快照。出现「需要手动恢复」或无法重连时，在宿主机查看 `journalctl -u sena-repo-updater.service -u sena-repo.service -n 100`，核实服务与备份后再处理。

## 裸机更新与卸载

```bash
senacli update                      # 在当前通道内升级（沿安装记录的通道，默认开发版 main）
senacli update --check              # 只检查：0=已最新，1=有更新，2=检查失败
senacli update --channel beta       # 最新预发布 tag（beta / rc）
senacli update --channel release    # 最新正式版 tag（stable 为别名）
senacli update --ref main           # 直接指定分支或 tag（保持锁定）
senacli uninstall --keep-data
senacli uninstall --purge-data
```

安装脚本会把上次使用的仓库地址和分支记录到 `/opt/sena-repo/.version`；更新时会从对应远程仓库拉取最新服务端代码，并保留数据库、游戏目录、补丁目录和环境配置。如果安装时用了镜像源，后续更新会自动继续使用它。

不带 `--channel` 时按安装记录里的**通道**（`dev` / `beta` / `release`）重新解析最新目标，所以 `release` / `beta` 用户下次 `senacli update` 仍能拿到新 tag，不会停在安装时的旧版本；显式用 `--ref` 时则保持锁定在那个分支或 tag。`--channel beta` / `release` 分别取最新的预发布 / 正式版 tag（`stable` 是 `release` 的别名；还没有对应 tag 时会提示改用其他通道或 `--ref`）。检查更新时会自动重试，并在直连不可用时改用 `SENA_GH_MIRROR` 镜像（默认 `https://gh-proxy.com/`，置空可禁用）；用上镜像后会把该地址写回安装记录。仍然失败时，报错会列出尝试过的源，可以用 `--repo-url` 换镜像源、`--ref` 直接指定 ref。只有直接运行 `install.sh`（不带 `--channel` / `--ref`）时，交互式终端下才会询问版本通道，回车保持当前通道。

更新会先在服务端仍在运行时准备好新代码和独立的 Python 环境，然后停服、切换目录、启动并轮询 `/api/health`（最长 2 分钟）。健康检查通过才写入新版本号；失败会自动切回上一份代码、恢复环境文件并重启旧版本，旧代码保留在 `/opt/sena-repo/server.prev`。更新前如果检测到正在进行的恢复（`.restore.lock` 被占用）会直接中止，避免打断恢复。

`senacli update --check` 只做检查、不执行更新：退出码 `0` 表示已是最新、`1` 表示有更新、`2` 表示检查失败（网络或通道没有可用 tag），适合放进脚本。

如果安装不完整（例如 `/usr/local/bin/senacli`、`/opt/sena-repo/venv` 或 systemd 单元缺失），再次运行安装脚本会自动检测并修复；也可以显式强制完整安装：

```bash
curl -fsSL https://gh-proxy.com/https://raw.githubusercontent.com/404-GCross/Sena-Repo/main/server/install.sh \
  | sudo SENA_REPO_URL=https://gh-proxy.com/https://github.com/404-GCross/Sena-Repo.git bash -s -- --update
```
