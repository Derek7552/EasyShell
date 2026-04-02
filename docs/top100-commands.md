# Shell 命令 Top 100

100 个最实用的 Shell 命令，按分类整理。

---

## 一、文件与目录操作

| # | 命令 | 用途 | 常用示例 | 关键参数 |
|---|------|------|----------|----------|
| 1 | `ls` | 列出目录内容 | `ls -la` | `-l` 详细列表, `-a` 含隐藏文件, `-h` 可读大小, `-t` 按时间排序 |
| 2 | `cd` | 切换目录 | `cd /var/log` | `..` 上一级, `~` 家目录, `-` 上次目录 |
| 3 | `pwd` | 显示当前路径 | `pwd` | — |
| 4 | `mkdir` | 创建目录 | `mkdir -p a/b/c` | `-p` 递归创建多级目录 |
| 5 | `rmdir` | 删除空目录 | `rmdir emptydir` | `-p` 递归删除空父目录 |
| 6 | `touch` | 创建空文件 | `touch newfile.txt` | `-t` 指定时间戳 |
| 7 | `cp` | 复制文件/目录 | `cp -r src/ dest/` | `-r` 递归复制目录, `-i` 覆盖前确认, `-p` 保留属性 |
| 8 | `mv` | 移动/重命名 | `mv old.txt new.txt` | `-i` 覆盖前确认, `-f` 强制覆盖 |
| 9 | `rm` | 删除文件/目录 | `rm -rf build/` | `-r` 递归删除, `-f` 强制删除, `-i` 逐个确认 |
| 10 | `ln` | 创建链接 | `ln -s target link` | `-s` 软链接（快捷方式）, 不加则硬链接 |
| 11 | `file` | 查看文件类型 | `file image.png` | — |
| 12 | `stat` | 查看文件详细信息 | `stat file.txt` | `-c` 自定义输出格式 |
| 13 | `tree` | 树状显示目录 | `tree -L 2` | `-L` 限制层级深度, `-d` 只显示目录 |
| 14 | `basename` | 提取文件名 | `basename /path/file.txt` | — |
| 15 | `dirname` | 提取目录名 | `dirname /path/file.txt` | — |

---

## 二、文件查看与编辑

| # | 命令 | 用途 | 常用示例 | 关键参数 |
|---|------|------|----------|----------|
| 16 | `cat` | 查看文件内容 | `cat -n file.txt` | `-n` 显示行号 |
| 17 | `head` | 查看文件前几行 | `head -n 20 file.txt` | `-n` 指定行数, `-c` 指定字节数 |
| 18 | `tail` | 查看文件末尾 | `tail -f app.log` | `-f` 实时跟踪, `-n` 指定行数 |
| 19 | `less` | 分页查看 | `less largefile.txt` | 空格翻页, `/` 搜索, `q` 退出 |
| 20 | `more` | 分页查看（简版） | `more file.txt` | 空格翻页, `q` 退出 |
| 21 | `vim` | 文本编辑器 | `vim config.yml` | `i` 编辑, `:wq` 保存退出, `:q!` 强制退出 |
| 22 | `nano` | 简易编辑器 | `nano notes.txt` | `^O` 保存, `^X` 退出 |
| 23 | `echo` | 输出文本 | `echo "Hello $USER"` | `-n` 不换行, `-e` 解析转义字符 |
| 24 | `printf` | 格式化输出 | `printf "%-10s %d\n" "name" 42` | 支持 C 风格格式化 |
| 25 | `tee` | 同时输出到终端和文件 | `cmd \| tee output.log` | `-a` 追加而非覆盖 |
| 26 | `diff` | 比较文件差异 | `diff file1 file2` | `-u` 统一格式, `-r` 递归比较目录 |
| 27 | `patch` | 应用补丁 | `patch < fix.patch` | `-R` 反向应用 |
| 28 | `wc` | 统计行/字/字节 | `wc -l file.txt` | `-l` 行数, `-w` 字数, `-c` 字节数 |
| 29 | `nl` | 添加行号 | `nl script.sh` | `-b a` 包含空行编号 |
| 30 | `truncate` | 截断文件 | `truncate -s 0 log.txt` | `-s` 指定大小（0 为清空） |

---

## 三、搜索与过滤

| # | 命令 | 用途 | 常用示例 | 关键参数 |
|---|------|------|----------|----------|
| 31 | `grep` | 搜索文本 | `grep -rn "error" .` | `-r` 递归, `-n` 行号, `-i` 忽略大小写, `-v` 反向, `-l` 只显示文件名 |
| 32 | `find` | 查找文件 | `find . -name "*.log"` | `-name` 按名称, `-type f/d` 文件/目录, `-size` 按大小, `-mtime` 按修改时间 |
| 33 | `locate` | 快速定位文件 | `locate nginx.conf` | `-i` 忽略大小写（依赖数据库，需 `updatedb`） |
| 34 | `which` | 查找命令路径 | `which python` | — |
| 35 | `whereis` | 查找命令相关文件 | `whereis gcc` | `-b` 只找二进制, `-m` 只找手册 |
| 36 | `sort` | 排序 | `sort -t: -k3 -n data` | `-n` 数字排序, `-r` 逆序, `-u` 去重, `-t` 分隔符, `-k` 指定列 |
| 37 | `uniq` | 去重 | `sort data \| uniq -c` | `-c` 统计次数, `-d` 只显示重复行（需先 sort） |
| 38 | `awk` | 文本处理 | `awk '{print $1}' file` | `-F` 指定分隔符, `$N` 第N列, `NR` 行号 |
| 39 | `sed` | 流编辑器 | `sed 's/old/new/g' file` | `-i` 原地修改, `s///g` 全局替换, `-n` 静默+`p`打印 |
| 40 | `cut` | 按列提取 | `cut -d: -f1 /etc/passwd` | `-d` 分隔符, `-f` 指定列, `-c` 按字符位置 |
| 41 | `tr` | 字符替换/删除 | `echo "HELLO" \| tr 'A-Z' 'a-z'` | `-d` 删除字符, `-s` 压缩重复字符 |
| 42 | `xargs` | 构建参数列表 | `find . -name "*.tmp" \| xargs rm` | `-I{}` 指定占位符, `-n` 每次传入N个参数, `-P` 并行数 |
| 43 | `comm` | 比较已排序文件 | `comm -12 file1 file2` | `-1` 去掉仅file1, `-2` 去掉仅file2, `-3` 去掉共有 |
| 44 | `join` | 按字段连接文件 | `join file1 file2` | `-t` 分隔符, `-1`/`-2` 指定连接列 |
| 45 | `paste` | 按列合并文件 | `paste file1 file2` | `-d` 指定分隔符 |

---

## 四、压缩与归档

| # | 命令 | 用途 | 常用示例 | 关键参数 |
|---|------|------|----------|----------|
| 46 | `tar` | 打包/解包 | `tar -czf archive.tar.gz dir/` | `-c` 创建, `-x` 解压, `-z` gzip, `-j` bzip2, `-f` 指定文件, `-v` 显示过程 |
| 47 | `gzip` | 压缩文件 | `gzip file.txt` | `-d` 解压, `-k` 保留原文件, `-9` 最高压缩 |
| 48 | `gunzip` | 解压 gzip | `gunzip file.txt.gz` | `-k` 保留压缩文件 |
| 49 | `zip` | 创建 zip 包 | `zip -r archive.zip dir/` | `-r` 递归包含目录, `-e` 加密 |
| 50 | `unzip` | 解压 zip | `unzip archive.zip` | `-d` 指定解压目录, `-l` 列出内容 |
| 51 | `bzip2` | bz2 压缩 | `bzip2 file.txt` | `-d` 解压, `-k` 保留原文件 |
| 52 | `xz` | xz 压缩 | `xz file.txt` | `-d` 解压, `-k` 保留原文件（压缩比最高） |

---

## 五、系统信息

| # | 命令 | 用途 | 常用示例 | 关键参数 |
|---|------|------|----------|----------|
| 53 | `uname` | 系统信息 | `uname -a` | `-a` 全部信息, `-r` 内核版本 |
| 54 | `hostname` | 主机名 | `hostname` | `-I` 显示 IP 地址 |
| 55 | `uptime` | 运行时间与负载 | `uptime` | — |
| 56 | `date` | 日期时间 | `date "+%Y-%m-%d %H:%M:%S"` | `+格式` 自定义输出格式 |
| 57 | `cal` | 日历 | `cal 2026` | `-3` 显示前后三个月 |
| 58 | `whoami` | 当前用户名 | `whoami` | — |
| 59 | `id` | 用户/组信息 | `id` | `-u` 只显示 UID, `-g` 只显示 GID |
| 60 | `w` | 查看登录用户 | `w` | — |
| 61 | `last` | 登录历史 | `last -10` | `-n` 指定显示条数 |
| 62 | `dmesg` | 内核日志 | `dmesg \| tail -50` | `-T` 显示可读时间 |

---

## 六、进程管理

| # | 命令 | 用途 | 常用示例 | 关键参数 |
|---|------|------|----------|----------|
| 63 | `ps` | 查看进程 | `ps aux` | `a` 所有用户, `u` 详细, `x` 含无终端进程, `-ef` 完整格式 |
| 64 | `top` | 实时进程监控 | `top` | `M` 按内存排序, `P` 按 CPU 排序, `q` 退出 |
| 65 | `htop` | 交互式进程监控 | `htop` | 需安装，比 top 更直观 |
| 66 | `kill` | 终止进程 | `kill -9 1234` | `-9` 强制终止, `-15` 优雅终止 |
| 67 | `killall` | 按名终止进程 | `killall firefox` | `-9` 强制终止 |
| 68 | `pkill` | 按模式终止 | `pkill -f "python app"` | `-f` 匹配完整命令行 |
| 69 | `nohup` | 后台持久运行 | `nohup ./server &` | 退出终端后进程仍运行，日志输出到 nohup.out |
| 70 | `bg` | 后台继续运行 | `bg %1` | 将 Ctrl+Z 暂停的任务放到后台继续 |
| 71 | `fg` | 切到前台 | `fg %1` | 将后台任务切回前台 |
| 72 | `jobs` | 查看后台任务 | `jobs -l` | `-l` 显示 PID |

---

## 七、磁盘与存储

| # | 命令 | 用途 | 常用示例 | 关键参数 |
|---|------|------|----------|----------|
| 73 | `df` | 磁盘空间 | `df -h` | `-h` 可读大小, `-T` 显示文件系统类型 |
| 74 | `du` | 目录大小 | `du -sh *` | `-s` 只显示总计, `-h` 可读大小 |
| 75 | `free` | 内存使用 | `free -h` | `-h` 可读大小 |
| 76 | `mount` | 挂载文件系统 | `mount /dev/sdb1 /mnt` | `-t` 指定类型, `-o` 挂载选项 |
| 77 | `umount` | 卸载文件系统 | `umount /mnt` | `-l` 延迟卸载 |
| 78 | `lsblk` | 列出块设备 | `lsblk` | `-f` 显示文件系统信息 |

---

## 八、权限与用户

| # | 命令 | 用途 | 常用示例 | 关键参数 |
|---|------|------|----------|----------|
| 79 | `chmod` | 修改文件权限 | `chmod 755 script.sh` | `+x` 加执行, `755`/`644` 数字方式, `-R` 递归 |
| 80 | `chown` | 修改所有者 | `chown user:group file` | `-R` 递归修改 |
| 81 | `chgrp` | 修改所属组 | `chgrp dev file.txt` | `-R` 递归修改 |
| 82 | `sudo` | 以管理员执行 | `sudo apt update` | `-i` 切到 root shell, `-u` 指定用户 |
| 83 | `su` | 切换用户 | `su - root` | `-` 加载目标用户完整环境 |
| 84 | `useradd` | 创建用户 | `sudo useradd -m newuser` | `-m` 创建家目录, `-s` 指定 shell |
| 85 | `passwd` | 修改密码 | `passwd` | — |

---

## 九、网络工具

| # | 命令 | 用途 | 常用示例 | 关键参数 |
|---|------|------|----------|----------|
| 86 | `ping` | 测试连通性 | `ping -c 4 google.com` | `-c` 指定次数, `-W` 超时时间 |
| 87 | `curl` | HTTP 请求 | `curl -s https://api.example.com` | `-O` 下载保持原名, `-o` 指定文件名, `-s` 静默, `-X` 指定方法, `-H` 请求头 |
| 88 | `wget` | 下载文件 | `wget -c URL` | `-c` 断点续传, `-O` 指定文件名, `-r` 递归下载 |
| 89 | `ssh` | 远程登录 | `ssh user@host` | `-p` 指定端口, `-i` 指定密钥 |
| 90 | `scp` | 远程复制 | `scp file user@host:/tmp/` | `-r` 递归复制, `-P` 指定端口 |
| 91 | `rsync` | 高效同步 | `rsync -avz src/ user@host:dest/` | `-a` 归档模式, `-v` 显示过程, `-z` 压缩, `--delete` 删除目标多余文件 |
| 92 | `netstat` | 网络连接 | `netstat -tlnp` | `-t` TCP, `-l` 监听, `-n` 数字显示, `-p` 显示进程 |
| 93 | `ss` | 网络连接（推荐） | `ss -tlnp` | 参数同 netstat，速度更快 |
| 94 | `ip` | 网络配置 | `ip addr show` | `addr` 地址, `route` 路由, `link` 接口 |
| 95 | `traceroute` | 路由追踪 | `traceroute google.com` | `-n` 不解析域名 |

---

## 十、其他实用命令

| # | 命令 | 用途 | 常用示例 | 关键参数 |
|---|------|------|----------|----------|
| 96 | `history` | 命令历史 | `history \| grep docker` | `!!` 重复上条, `!N` 执行第N条 |
| 97 | `alias` | 命令别名 | `alias ll='ls -la'` | 写入 `~/.bashrc` 可永久生效 |
| 98 | `export` | 设置环境变量 | `export PATH=$PATH:/opt/bin` | 子进程可继承 |
| 99 | `crontab` | 定时任务 | `crontab -e` | `-e` 编辑, `-l` 列出, 格式: `分 时 日 月 周 命令` |
| 100 | `man` | 查看帮助手册 | `man grep` | `-k` 按关键词搜索手册 |

---

## 新手学习路线

**第一周：** `cd`, `ls`, `cat`, `cp`, `mv`, `rm`, `mkdir`, `pwd`, `echo`, `man`

**第二周：** `grep`, `find`, `chmod`, `tail`, `head`, `less`, `vim`, `ssh`, `tar`, `history`

**第三周：** `ps`, `kill`, `curl`, `df`, `du`, `free`, `sort`, `wc`, `alias`, `export`

**第四周：** `awk`, `sed`, `xargs`, `rsync`, `crontab`, `tee`, `tr`, `cut`, `nohup`, `ss`
