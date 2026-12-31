# Vercel 部署清单

部署方只需要在网页上点几下，这里的配置已经写好，**不要删**。

- 框架：Vite（自动识别）
- 构建命令：`npm run build`
- 输出目录：`dist`
- Node 版本：22（写在 `package.json` 的 `engines`）
- 路由：HashRouter（`/#/product/xxx`），静态托管无需 rewrite
- 环境变量（Vercel → Settings → Environment Variables）：

| 名称 | 值 |
|---|---|
| `VITE_SUPABASE_URL` | `https://mkxmavoswpbbtfstkvgx.supabase.co` |
| `VITE_SUPABASE_ANON_KEY` | 复制 `.env.local` 第二行等号后面的整段（`eyJ` 开头） |

> `.env.local` 已被 `.gitignore` 排除，不会上传到 GitHub；Vercel 构建时用上面两个变量注入。
> 两个变量都加到 **Production**（建议同时加 Preview 和 Development）。

部署完成后建议在 Supabase 里补一步：
Authentication → URL Configuration → **Site URL** 填 Vercel 域名（以后做邮箱确认/改密码会用到）。
