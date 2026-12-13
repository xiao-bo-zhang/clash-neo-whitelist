# clash-neo-whitelist

Clash Neo 分应用白名单（68 包）— 中国大陆优化

## 说明

本仓库提供一份面向中国大陆使用场景优化的 Clash Neo 分应用白名单，共 68 个应用包名。启用分应用白名单后，仅名单内的应用走代理，其余应用直连，可减少不必要的代理流量与耗电，并降低国内应用的访问延迟。

名单涵盖 Google 服务与应用、Telegram、X（Twitter）、Reddit、WhatsApp、ChatGPT、Claude、Grok、Perplexity、GitHub、Notion、Microsoft 系应用、应用商店与 F-Droid、金融与交易应用等常用海外服务及相关系统组件。

## 文件

- `whitelist.txt` — 白名单本体，共 68 行，每行一个 Android 包名。
- `README.md` — 本说明文件。

原始文件地址：

```text
https://raw.githubusercontent.com/xiao-bo-zhang/clash-neo-whitelist/main/whitelist.txt
```

## 使用方法

1. 下载或复制 `whitelist.txt` 的全部内容。
2. 在 Clash Neo 的分应用代理 / 白名单设置中导入该名单，或按包名逐项勾选对应应用。
3. 保存设置，并重新连接 VPN 使其生效。
4. 未安装的应用可忽略，或按个人需要增删包名。

## 维护说明

- 增删应用时请保持每行一个包名，不要添加多余空格或注释，以免导入失败。
- 本名单以 `whitelist.txt` 为准，当前共 68 包。
