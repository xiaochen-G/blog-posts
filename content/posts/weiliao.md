---
title: "开源一个自建聊天系统：微聊 Weiliao 部署教程"
date: 2026-12-08T18:00:00+08:00
draft: false
url: "/posts/weiliao.html"
aliases: ["/posts/weiliao/"]
tags: ["聊天室", "Go", "自建服务"]
categories: ["折腾"]
description: "微聊 Weiliao 是一个单二进制自建聊天系统：私聊、群聊、好友、朋友圈、图片语音视频文件消息都有，数据存在自己的服务器上。这篇是给新手的详细部署教程，从准备服务器和域名，到下载、配置、systemd 开机自启、Caddy 自动 HTTPS、注册第一个账号和数据备份，一步步照着做即可。"
---

我把自己在用的聊天系统整理开源了，名字叫 **微聊 Weiliao**。

它不是套壳网页，也不需要你再去装一堆数据库和中间件：服务端就是一个 Go 程序，前端页面、样式、脚本全部打包在同一个二进制文件里，数据存在 SQLite 和本地文件夹中。下载一个文件，放到服务器上，配好域名和 HTTPS，就能拥有一个自己的聊天站。

源码和下载地址：

- GitHub：<https://github.com/xiaochen-G/weiliao>
- 程序下载：<https://github.com/xiaochen-G/weiliao/releases>

这篇教程按“第一次部署也能照着做”的标准写。你不需要会写代码，只要会复制命令、改几个占位符就行。

## 它有什么功能

微聊现在包含这些功能：

- 注册、登录，注册用 4 位图片验证码，不依赖 Cloudflare
- 默认官方群聊，所有注册用户自动加入
- 私聊、群聊、好友申请、通讯录、备注、拉黑
- 文字、图片、语音、视频、文件消息
- 引用回复、撤回、转发、@ 群成员、搜索
- 未读数、私聊已读、置顶、免打扰
- 群公告、群头像、邀请链接、群管理员、踢人、重新加回
- 朋友圈，可以发文字、图片、视频，能点赞和评论
- 灵魂匹配、个人资料、头像、签名、地区、认证徽章
- 站长管理后台，可以看用户、消息、群聊，能禁用用户和删除消息
- 手机和电脑浏览器都能用

它不包含音视频通话，也不包含支付。定位就是一个轻量、能自己掌控数据的聊天系统，适合个人、朋友小圈子、社团或者小团队使用。

## 部署前准备

你需要准备三样东西：

1. **一台 Linux 服务器**：本文以 Debian / Ubuntu、x86_64 架构为例。1 核 CPU、1GB 内存通常够起步；图片、视频、文件发得多，就多准备一点硬盘。
2. **一个域名**：例如 `chat.example.com`。文中所有 `chat.example.com` 都要换成你自己的域名。
3. **能登录服务器的 SSH**：后面的命令都在服务器终端里执行。命令前面的 `sudo` 表示用管理员权限执行，系统问密码时输入你的服务器密码即可，输入时屏幕不显示字符是正常的。

先把域名解析到服务器：到你的域名服务商后台，给准备使用的子域名添加一条 A 记录，指向服务器公网 IP。例如：

```text
主机记录：chat
记录类型：A
记录值：你的服务器公网 IP
```

同时确认服务器防火墙或云服务商安全组已经放行 **80** 和 **443** 端口。80 用来让 Caddy 申请 HTTPS 证书，443 是正式访问端口。

> 如果你暂时没有域名，也可以先跳到“先在本机试运行”那一节，在服务器本机验证程序能启动。正式给别人用时，还是建议配域名和 HTTPS。

## 第一步：下载程序

打开下载页面：

<https://github.com/xiaochen-G/weiliao/releases>

下载 Linux amd64 版本，文件名类似：

```text
weiliao-linux-amd64
```

把文件上传到服务器你的用户目录。上传方法不限：可以用云服务商的文件管理、WinSCP、FinalShell，或者在自己电脑上用 `scp`。例如文件在自己电脑当前目录时：

```bash
scp weiliao-linux-amd64 用户名@服务器IP:~/
```

上传完成后，SSH 登录服务器，确认文件在当前目录：

```bash
ls -lh weiliao-linux-amd64
```

能看到文件大小，就说明上传成功。

## 第二步：先在本机试运行

先不要急着配域名，我们先确认程序本身能跑。

给程序加执行权限：

```bash
chmod +x weiliao-linux-amd64
```

然后启动它。把命令里的密码换成你自己的强密码，这个密码以后用来登录站长后台：

```bash
CHATROOM_ADMIN_PASSWORD='换成你自己的强密码' ./weiliao-linux-amd64
```

如果看到类似输出：

```text
listening on 127.0.0.1:8090
```

说明程序已经启动。不要关这个终端，另外开一个 SSH 窗口，执行：

```bash
curl http://127.0.0.1:8090/api/health
```

正常返回：

```json
{"ok":true}
```

这表示程序活着。第一次运行会在当前目录生成 `data/` 文件夹，数据库和上传文件都放在里面。试运行结束后，回到第一个终端按 `Ctrl+C` 停掉程序。

注意：默认监听 `127.0.0.1:8090`，意思是只允许服务器本机访问，外网还打不开。这是故意的，正式部署时我们让 Caddy 在前面负责 HTTPS，再把请求转给微聊。这样更安全，也不用把 8090 端口暴露到公网。

## 第三步：安装到正式目录

正式部署时，把程序放到 `/opt/weiliao`，数据也放在那里，方便以后备份和升级。

先创建专门运行微聊的系统用户和目录：

```bash
sudo useradd --system --home /opt/weiliao --shell /usr/sbin/nologin weiliao
sudo mkdir -p /opt/weiliao/data
```

如果第一条提示用户已经存在，可以忽略，继续执行后面的命令。

把刚下载的程序复制过去并改名为 `weiliao`：

```bash
sudo cp weiliao-linux-amd64 /opt/weiliao/weiliao
sudo chmod +x /opt/weiliao/weiliao
sudo chown -R weiliao:weiliao /opt/weiliao
```

最后一条是把目录权限交给 `weiliao` 用户。以后程序用这个用户运行，不需要 root 权限，安全性更好。

## 第四步：写配置文件

微聊用环境变量配置。创建一个配置文件 `/etc/weiliao.env`：

```bash
sudo tee /etc/weiliao.env >/dev/null <<'EOF'
CHATROOM_DATA=/opt/weiliao/data
CHATROOM_ADDR=127.0.0.1:8090
CHATROOM_ADMIN_PASSWORD=换成你自己的强密码
EOF
sudo chmod 600 /etc/weiliao.env
```

三项配置的意思是：

- `CHATROOM_DATA`：数据目录。数据库、头像、图片、语音、视频、文件都存这里。
- `CHATROOM_ADDR`：程序监听地址。保持 `127.0.0.1:8090` 即可，外网访问交给 Caddy。
- `CHATROOM_ADMIN_PASSWORD`：站长后台密码。一定要换成自己的强密码，不要用示例文字，也不要和聊天账号密码相同。

`chmod 600` 是把配置文件权限收紧，只有管理员能看。因为里面有后台密码，这一步不要省。

## 第五步：设置开机自启

我们用 systemd 管理微聊，这样服务器重启后它会自动启动，程序意外退出也会自动拉起。

创建服务文件：

```bash
sudo tee /etc/systemd/system/weiliao.service >/dev/null <<'EOF'
[Unit]
Description=Weiliao chatroom
After=network.target

[Service]
User=weiliao
Group=weiliao
WorkingDirectory=/opt/weiliao
EnvironmentFile=/etc/weiliao.env
ExecStart=/opt/weiliao/weiliao
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF
```

然后启用并启动：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now weiliao
sudo systemctl status weiliao
```

看到 `active (running)` 就成功了。按 `q` 可以退出状态查看界面。

再检查一次本机接口：

```bash
curl http://127.0.0.1:8090/api/health
```

返回 `{"ok":true}`，说明后台服务已经正常运行。

以后常用的管理命令是：

```bash
# 看日志
sudo journalctl -u weiliao -f

# 重启
sudo systemctl restart weiliao

# 停止
sudo systemctl stop weiliao

# 启动
sudo systemctl start weiliao
```

## 第六步：安装 Caddy 并启用 HTTPS

Caddy 是一个很好用的 Web 服务器，能自动申请和续期 HTTPS 证书。我们用它把你的域名转发到微聊的 8090 端口。

Debian / Ubuntu 可以按 Caddy 官方仓库安装：

```bash
sudo apt update
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install -y caddy
```

安装完成后，编辑 Caddy 配置文件。可以用你顺手的编辑器，例如 `nano`：

```bash
sudo nano /etc/caddy/Caddyfile
```

把内容改成下面这样，并把 `chat.example.com` 换成你的真实域名：

```caddyfile
chat.example.com {
    reverse_proxy 127.0.0.1:8090
}
```

保存后重载 Caddy：

```bash
sudo systemctl reload caddy
sudo systemctl status caddy
```

第一次访问时，Caddy 会自动向证书机构申请 HTTPS 证书，前提是域名已经正确解析到这台服务器，并且 80、443 端口能从公网访问。DNS 刚改完时可能要等几分钟。

然后在浏览器打开：

```text
https://chat.example.com
```

把域名换成你自己的。能看到微聊登录/注册界面，部署就基本完成了。

## 第七步：注册第一个账号

部署好后，**先自己注册第一个账号**，不要先把地址发给别人。第一个注册的用户会自动成为默认官方群聊的群主，后面管理群公告、管理员等都靠这个账号。

操作步骤：

1. 打开你的聊天室域名。
2. 点“注册 / 登录”，再点“去注册”。
3. 填用户名和密码。用户名可以是 2-20 位汉字、字母、数字或下划线，密码 6-64 位。
4. 输入图片里的 4 位验证码。看不清就点验证码图片，会换一张新的。
5. 点“注册并进入”。

注册成功后会自动进入默认官方群聊。你可以先发一条测试消息，再点开通讯录、发现、我的等页面看看是否正常。

站长后台地址是：

```text
https://chat.example.com/admin
```

用前面配置的 `CHATROOM_ADMIN_PASSWORD` 登录。后台可以查看用户、聊天记录和群聊列表，也可以禁用用户、删除消息。后台密码不要告诉别人。

## 数据备份

微聊的数据都在 `/opt/weiliao/data` 里，包括：

- `chat.db`：SQLite 数据库，用户、消息、好友、群聊、朋友圈等都在里面
- 头像、图片、语音、视频、文件等上传内容

备份时建议先停服务，再打包整个数据目录。这样能避免数据库正在写入时复制出不一致的备份：

```bash
sudo systemctl stop weiliao
sudo tar -czf weiliao-backup-$(date +%F).tar.gz -C /opt/weiliao data
sudo systemctl start weiliao
```

命令会在当前目录生成一个带日期的备份包，例如 `weiliao-backup-2026-12-08.tar.gz`。请把备份包下载到自己电脑或传到云盘，不要只留在同一台服务器上。服务器硬盘坏了，程序和备份会一起没。

恢复备份时，先停服务，再把 `data/` 解压回去：

```bash
sudo systemctl stop weiliao
sudo tar -xzf weiliao-backup-YYYY-MM-DD.tar.gz -C /opt/weiliao
sudo chown -R weiliao:weiliao /opt/weiliao/data
sudo systemctl start weiliao
```

把文件名换成你的实际备份文件名。恢复会覆盖当前数据，操作前最好再给现状做一份备份。

## 以后怎么升级

升级时不要动数据目录，只替换程序文件：

1. 先按上面的方法备份数据。
2. 从 Releases 下载新版 `weiliao-linux-amd64` 并上传到服务器。
3. 停服务，替换二进制，恢复权限，再启动：

```bash
sudo systemctl stop weiliao
sudo cp weiliao-linux-amd64 /opt/weiliao/weiliao
sudo chmod +x /opt/weiliao/weiliao
sudo chown weiliao:weiliao /opt/weiliao/weiliao
sudo systemctl start weiliao
sudo systemctl status weiliao
```

最后打开域名确认能登录、消息还在，就升级完成了。

## 常见问题排查

### 打开域名显示 502

502 通常表示 Caddy 找不到后面的微聊程序。先检查微聊服务和本机接口：

```bash
sudo systemctl status weiliao
curl http://127.0.0.1:8090/api/health
sudo journalctl -u weiliao -n 100 --no-pager
```

如果 `curl` 不返回 `{"ok":true}`，先看日志里最后一行报错。常见原因是配置文件路径写错、数据目录权限不对，或 8090 端口被别的程序占用。

### 本机 curl 正常，浏览器打不开

这时问题多半在域名、端口或 Caddy：

- 域名 A 记录是否指向这台服务器的公网 IP
- 云服务器安全组和系统防火墙是否放行 80、443
- Caddy 是否正在运行
- Caddyfile 里的域名是否写错

检查 Caddy：

```bash
sudo systemctl status caddy
sudo journalctl -u caddy -n 100 --no-pager
```

### HTTPS 证书申请失败

先确认域名解析已经生效，并且从公网能访问服务器 80 端口。证书申请期间不要反复重启 Caddy，等几分钟再看日志。域名还没解析到这台机器时，证书一定申请不下来。

### 注册时验证码总是不对

验证码 5 分钟有效，而且不管输对输错，核对一次就会作废。输错后不要拿同一张图反复试，点图片换一张新的再输入。也不要连续快速点很多次，取验证码有频率限制。

### 忘记站长后台密码

改 `/etc/weiliao.env` 里的 `CHATROOM_ADMIN_PASSWORD`，然后重启微聊：

```bash
sudo systemctl restart weiliao
```

新密码马上生效。聊天用户自己的账号密码不受影响。

### 上传图片、视频或文件失败

先看大小限制：头像和群头像最大 2MB，图片消息最大 10MB，语音最大 2MB，视频和文件最大 50MB。再检查磁盘空间和数据目录权限：

```bash
df -h
sudo ls -ld /opt/weiliao/data
sudo journalctl -u weiliao -n 100 --no-pager
```

### 8090 端口被占用

可以换一个端口。修改 `/etc/weiliao.env`：

```text
CHATROOM_ADDR=127.0.0.1:18090
```

同时把 Caddyfile 里的反代地址改成：

```caddyfile
chat.example.com {
    reverse_proxy 127.0.0.1:18090
}
```

然后重启微聊、重载 Caddy：

```bash
sudo systemctl restart weiliao
sudo systemctl reload caddy
```

## 安全提醒

- 正式公开使用一定要上 HTTPS，不要长期用 HTTP 裸奔。
- 站长后台密码要足够强，不要和聊天账号密码相同。
- `/etc/weiliao.env` 保持 `600` 权限，不要把真实密码发到公开页面、截图或 GitHub。
- 部署完成后先自己注册第一个账号，再把地址分享给别人。
- 定期备份 `/opt/weiliao/data`，并把备份放到服务器之外。
- 不要把数据目录直接做成静态文件目录对外开放，媒体文件由程序自己的接口提供。

## 结尾

到这里，你应该已经有了一个跑在自己服务器上的聊天系统：能注册、能私聊群聊、能发图片语音文件、能发朋友圈，后台也能管理用户和消息。

微聊的代码以 MIT 协议开源，欢迎自取、修改和二次开发。如果你部署时卡在某一步，先看 `sudo journalctl -u weiliao -n 100 --no-pager` 的日志输出，大部分问题都能从最后几行找到原因。
