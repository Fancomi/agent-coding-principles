# 无密码传输：rsync 极简方案（Agent 速查版）

> 适用于已获授权的开发机、本地 Mac 和集群。rsync daemon 使用独立的密码文件，免交互输入不等于无认证，也不提供传输加密。
> `myuser` 和 `DEV_IP` 是占位符。按[《Git 提交与隐私保护》](Git提交与隐私保护.md)处理凭据：由管理员或密钥管理工具在仓库和共享目录之外预置口令文件，创建时即限定为仅属主可读写（`600`）。不要把口令填进命令、文档、会话或日志。

---

## 0. 速查表（先看这个）

先在发送端执行 `rsync --version` 判断客户端类型，两种写法不要混用：

- 首行含 `openrsync`（新版 macOS 自带）：用 `rsync://myuser@IP:8022/data/` 形式，端口写在 URL 里。
- 其他（GNU rsync，Linux 开发机或自行安装的 rsync）：用 `--port=8022` + `myuser@IP::data/` 形式。

| 场景 | 命令（在发送端执行） |
|---|---|
| 本地 → 开发机（GNU rsync） | `rsync --port=8022 --password-file="$HOME/rsync_client.passwd" -avz ./local_dir/ myuser@DEV_IP::data/` |
| 本地 → 开发机（openrsync） | `rsync -avz --password-file="$HOME/rsync_client.passwd" ./local_dir/ rsync://myuser@DEV_IP:8022/data/` |
| 开发机 → 本地 | `rsync --port=8022 --password-file="$HOME/rsync_client.passwd" -avz myuser@DEV_IP::data/remote_dir/ ./local_dir/` |
| 开发机 A → 开发机 B（在 A 上执行，B 已完成第 1 节配置） | `rsync --port=8022 --password-file="$HOME/rsync_client.passwd" -avz /path/on_A/ myuser@DEV_B_IP::data/` |

本地 Mac 若是 openrsync，"开发机 → 本地"同样改用 `rsync://myuser@DEV_IP:8022/data/remote_dir/` 形式。

**前提**：目标开发机已完成一次「第 1 节」配置；发送端已完成「第 2 节」配置。

---

## 1. 目标开发机：一次性配置（只做一次）

> ⚠️ `--password-file=~/...` 这类写法里的 `~` 不会被 shell 展开，全程使用 `$HOME` 或绝对路径。

```bash
# 0. 确认路径变量（后续步骤均依赖此变量）
#    磁盘阵列等挂载目录不在 $HOME 时，把 BASE 显式写成挂载路径，例如 BASE=$HOME/datasets_0
#    （无 root 环境下已验证可用）
BASE=$HOME
RCONF=$BASE/rsync_conf
RDATA=$BASE/rsync_data

# 1. 创建目录
mkdir -p $RCONF $RDATA

# 2. 写配置文件（用绝对路径展开后写入）
cat > $RCONF/rsyncd.conf << EOF
use chroot = no
port = 8022
secrets file = $RCONF/rsyncd.passwd
[data]
path = $RDATA/
read only = no
auth users = myuser
hosts allow = *
EOF

# 3. 服务端口令文件每行格式为 用户名:口令，用户名与 auth users 一致
passfile="$RCONF/rsyncd.passwd"
[[ -f "$passfile" && ! -L "$passfile" && -O "$passfile" && -s "$passfile" ]] || exit 1
chmod 600 "$passfile" || exit 1
chmod 777 $RDATA/

# 4. 启动服务（必须用绝对路径，不能用 ~）
#    pkill -9 rsync 会杀掉本机所有 rsync 进程，包括正在进行的传输
pkill -9 rsync; sleep 1
rsync --daemon --config=$RCONF/rsyncd.conf
ss -tlnp | grep 8022

# 5. 开启 daemon 按需重启 cron（每 10 分钟检查，rsync 进程数超过 60 时视为异常并重启）
CRON="*/10 * * * * PATH=/usr/local/bin:/usr/bin:/bin; n=\$(ps -ef | grep 'rsync --daemon' | grep -v grep | wc -l); [ \"\$n\" -gt 60 ] && { pkill -9 rsync; sleep 2; rsync --daemon --config=$RCONF/rsyncd.conf; }"
( crontab -l 2>/dev/null | grep -v 'rsync --daemon'; echo "$CRON" ) | crontab -
crontab -l | tail -1
```

---

## 2. 发送端配置（集群 / 本地 Mac，做一次）

```bash
# 发送端预置同一口令，只存口令本身，不含用户名
passfile="$HOME/rsync_client.passwd"
[[ -f "$passfile" && ! -L "$passfile" && -O "$passfile" && -s "$passfile" ]] || exit 1
chmod 600 "$passfile" || exit 1
```

---

## 3. 可选：设置别名（省去重复输入，GNU rsync 写法）

在 `~/.bashrc` 中添加：

```bash
DEV_IP="10.xx.xx.xx"   # 替换为开发机 IP
RPASS="$HOME/rsync_client.passwd"

push() { rsync --port=8022 --password-file="$RPASS" -avz "$1" myuser@$DEV_IP::data/"${2:-}"; }
pull() { rsync --port=8022 --password-file="$RPASS" -avz myuser@$DEV_IP::data/"$1" "${2:-.}"; }
```

之后直接：

```bash
push ./my_code/          # 推到开发机
pull results/ ./local/   # 从开发机拉
```

---

## 4. 踩坑清单（Agent 执行前必读）

1. **`~` 不展开**：`--password-file=~/...`、配置文件和启动命令里都不要用 `~`，一律 `$HOME` 或绝对路径。
2. **密码文件权限**：两端都用 Bash 检查口令文件是当前用户拥有的非空普通文件，拒绝符号链接，权限收紧为 `600`。不输出文件内容。
3. **客户端类型决定写法**：openrsync 必须用 `rsync://myuser@IP:8022/data/`；GNU rsync 用 `--port=8022` + `myuser@IP::data/`。先 `rsync --version` 再选，**两种写法不要混用**。
4. **端口**：统一 `8022`；启动后 `ss -tlnp | grep 8022` 验证监听。
5. **数据目录**：`$RDATA/` 权限 `777`，传输目标为 `::data/`（对应配置中的 `[data]`）。
6. **磁盘阵列路径**：挂载目录不能通过 `$HOME` 推得时，必须在第 1 节把 `BASE` 显式写成挂载路径。
7. **修改配置后**：`pkill -9 rsync; sleep 1; rsync --daemon --config=...` 重启生效；注意这会中断正在进行的传输。
8. **传输排错**：先确认端口监听、密码文件存在且 600、文件名/路径是否有拼写问题（rsync 对路径敏感）。
