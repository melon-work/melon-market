# Melon Work 插件市场

[English](./README.md) | **简体中文**

本仓库是 [Melon Work](https://github.com/melon-work/melon) 的官方插件市场索引。Melon Work 从这里读取 `index.json`，得到「市场」页里可以安装、更新、卸载的插件列表。

## 工作方式

- `index.json` 是市场索引（schema 版本 1），以静态文件的形式经 GitHub Pages 提供：`https://melon-work.github.io/melon-market/index.json`。
- 插件包是标准 zip 文件，命名为 `<名称>-<版本>-<平台>.zip`。官方插件包随插件本身发布：Water 套件挂在 [water](https://github.com/melon-work/water/releases) 仓库的 Releases，melon-help 与 ai-claude 挂在 [melon-plugins](https://github.com/melon-work/melon-plugins/releases) 仓库的 Releases，Cloud Tunnel 挂在 [melon-remote](https://github.com/melon-work/melon-remote/releases) 仓库的 Releases。索引里每条 `artifacts[]` 给出下载地址，以及 SHA-256 校验和与字节数。
- 没有自己可执行文件的插件（如 melon-help）按平台 `any` 发布。
- `bundles[]` 的一条把同属一组的插件归在一起，「市场」页把它们显示为一张卡片，带「全部安装」按钮。Water 套件就是一个这样的组。
- Melon Work 后端在解包前校验每次下载的 SHA-256，校验和与索引不符的包不会被安装。

## 让 Melon Work 指向本市场

在 `melon-sys.toml` 中配置：

```toml
[market]
index_url = "https://melon-work.github.io/melon-market/index.json"
```

## 第三方插件

插件包不必托管在 Melon Work 这里。工件的 `url` 与 `mirrors` 可以指向任意公开的 HTTP(S) 地址，所以本仓库可以收录第三方插件的索引条目，而插件包留在作者自己的托管上。

提交插件：

1. 打包插件并写出它的索引条目。插件包是一个 zip，布局与安装后的插件目录相同，插件自己的 `manifest.json` 在根目录。索引条目要符合下面的规则。
2. 用读取了更新后索引本地副本的 Melon Work 后端测试插件包：能列出、能安装、能运行。
3. 向 `index.json` 添加该插件的条目并提交 Pull Request，由维护者审核合并。

提交内容必须满足以下规则：

- `id` 以 `#` 开头，其后只能是小写字母、数字或连字符；前缀 `host`、`key-`、`client-`、`core-` 为保留前缀。
- `versions[]` 按语义化版本降序排列；每个版本唯一，且与包内 `manifest.json` 的版本一致。
- 每个版本在 `artifacts[]` 中至少有一条，带 `platform`、`format`（`zip`）、`url`、`sha256`、`size`。
- 已发布的 `(id, version, platform)` 组合不可变；要改动就发布新版本。
- 单个包不超过 256 MiB，整份索引不超过 4 MiB。

## 当前状态

索引收录的是官方插件：Water 套件（十一个插件，另作为一个整体提供）、melon-help、ai-claude 和 Cloud Tunnel。它们随 Melon Work 的每个公开版本发布。目前已发布的包是 Windows x64 的。
