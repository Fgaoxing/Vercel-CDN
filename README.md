# Vercel-CDN

一个基于 Vercel 的 CDN 加速方案：通过 CNAME 指向本项目提供的加速域名，将请求反向代理到 Vercel，从而获得更好的访问体验。

> **重要通知（域名迁移）**  
> 由于 `yt-blog.top` 将于 2027-11 到期，项目域名已更换：  
> `vercel.cdn.yt-blog.top` → `vercel.cdn.fgx0.cn`  
> **本次更换后不再再次更换。** 详情见 [Issue #5](https://github.com/Fgaoxing/Vercel-CDN/issues/5)。

![域名迁移示意](./assets/domain-change.svg)

## 快速使用

如果你之前已经在使用本项目，只需要把 CNAME 目标从旧域名改成新域名即可。

![CNAME 设置示意](./assets/cname-setup.svg)

### 1. 修改 DNS（推荐）

在你的 DNS 服务商控制台中，为你的自定义域名添加/修改一条 **CNAME** 记录：

| 类型 | 主机记录 | 记录值（目标） |
|---|---|---|
| CNAME | `cdn`（示例） | `vercel.cdn.fgx0.cn` |

示例：

```text
cdn.example.com  CNAME  vercel.cdn.fgx0.cn
```

### 2. 旧域名用户迁移

请将原来的记录值：

```text
vercel.cdn.yt-blog.top
```

替换为：

```text
vercel.cdn.fgx0.cn
```

相关域名迁移映射（来自 Issue #5）：

```text
*.yt-blog.top        -> *.fgx0.cn
www.yt-blog.top      -> blog.fgx0.cn
vercel.cdn.yt-blog.top -> vercel.cdn.fgx0.cn
*@yt-blog.top        -> *@fgx0.cn
```

## 部署（自托管）

本仓库可直接部署到 Vercel：

1. Fork 本仓库
2. 在 Vercel 中导入该仓库并部署
3. 在 Vercel 项目中绑定你的域名
4. 按上面的方式设置 CNAME

仓库内的 `vercel.json` 已包含基础缓存头配置，可按需调整。

## 注意事项

- 请勿用于违法违规项目，否则后果自负。
- 请勿在代码/配置中继续使用旧域名 `vercel.cdn.yt-blog.top`。
- 如果你是通过 CNAME 接入，只需修改 DNS 记录值，无需改动业务代码。
- DNS 生效时间取决于你的服务商与 TTL，通常几分钟到数小时不等。
- 如遇问题，请到 [Issues](https://github.com/Fgaoxing/Vercel-CDN/issues) 反馈。

## 变更记录（参考仓库历史）

- `1554ac1` Update index.html
- `feec629` Merge pull request #3 (patch-1)
- `01654b6` / `160c80e` / `f788ab6` / `2a1ebc4` / `c55be09` Update index.html
- `3440ae4` / `2d7bfec` Add files via upload
- `7ace7b8` Initial commit

## 致谢

感谢所有使用与支持本项目的朋友，也欢迎帮忙转告域名更换信息。
