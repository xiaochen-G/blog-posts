---
title: "推荐一个自建小工具：DNSHE 域名管家"
date: 2026-11-07T09:44:00+08:00
draft: false
url: "/posts/dnshe-panel.html"
aliases: ["/posts/dnshe-panel/"]
tags: ["DNSHE", "免费域名", "自建服务"]
categories: ["折腾"]
description: "我在 DNSHE 攒了十几个免费域名，怕过期又懒得一个个手点续费，干脆给它做了个管理面板：集中管理、每日自动续费、永久升级中心，开放注册免费使用。"
---

![仪表盘](https://jsd.onmicrosoft.cn/gh/xiaochen-G/cdnya@v1.1.21/blog/images/uqozqprvtrghvnqq.png)

我在 DNSHE 前前后后攒了 14 个免费域名，全靠官方后台一个个点着管。免费域名最怕的就是忘续费——过期被别人抢注，就真没了。索性给它做了个管理面板，一个页面全管好：

- **集中管理**：域名列表、解析记录增删改、Whois、一键续费都在面板里
- **每日自动续费**：到期前 30 天内自动续上，再也不用惦记
- **永久升级中心**：升级任务和助力记录清清楚楚
- **凭证加密保存**：续费执行记录、账号操作日志都可查

已经开放注册，免费使用，有 DNSHE 免费域名的朋友可以试试：[DNSHE 域名管家](https://apidns.de5.net)

几张实际界面（敏感信息已打码）：

![DNSHE 域名管家主页](https://jsd.onmicrosoft.cn/gh/xiaochen-G/cdnya@v1.1.21/blog/images/c5b3k039iofbyygb.png)
*主页：你的 DNSHE 域名，一个面板全管好*

![域名列表](https://jsd.onmicrosoft.cn/gh/xiaochen-G/cdnya@v1.1.21/blog/images/7mnonp5xk2yi894f.png)
*域名列表：14 个域名集中管理*

![永久升级中心](https://jsd.onmicrosoft.cn/gh/xiaochen-G/cdnya@v1.1.21/blog/images/jh5yv8fcj0kh7na3.png)
*永久升级中心：升级任务与助力记录*

今早刚用它把 piq.cc.cd 和 mass.cc.cd 托管到了 Cloudflare——面板新加的「DNS 服务器」设置，委派出去的域名会自己在详情页提示你去第三方管理解析，不会有人对着不生效的记录白忙活。
