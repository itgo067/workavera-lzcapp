# workavera-lzcapp

Workavera 的**懒猫微服打包仓**。这里只放打包相关文件，源码与移植补丁在 fork 里：

- 源码 fork（含移植补丁）：https://github.com/itgo067/workavera （分支 `lazycat`）
- 镜像来源：`ghcr.io/itgo067/workavera`，由 fork 的 CI 在推 `v*` tag 时构建

## 这个仓里有什么

| 文件 | 作用 |
|---|---|
| `package.yml` | 包名、版本、多语言、权限、平台支持 |
| `lzc-manifest.yml` | 服务、路由、OIDC 回调、文件选择器注入、数据卷 |
| `lzc-build.yml` | 打包配置（manifest、content、icon、输出目录） |
| `lzc-deploy-params.yml` | 安装时让用户设置首启管理员邮箱与密码 |
| `content/lazycat-injects/` | 文件选择器拦截器脚本 |
| `.github/lazycat-action.yml` | 版本源、镜像来源、商店提交元数据 |
| `.github/workflows/lazycat.yml` | 调用 `ca-x/lazycat-github-action@v1` |

## 工作流

```
上游 xusenlin/workavera 发新版 v0.4.0
        ↓  手动 git merge（冲突在这一步暴露）
itgo067/workavera 分支 lazycat
        ↓  打 tag v0.4.0 并 push
fork CI 构建镜像 → ghcr.io/itgo067/workavera:0.4.0
        ↓  本仓 Action 按 image 版本源跟版
自动 bump package.yml.version → 打包 → 复制镜像到懒猫仓 → 提交审核
```

触发方式：

- **定时**：每周二 06:23 UTC 自动检查 ghcr 是否有新 semver tag
- **手动**：`gh workflow run lazycat.yml -f operation=publish-official`
- **tag**：在本仓推 `v*` tag 也会触发

## 必需 Secret

| Secret | 用途 |
|---|---|
| `LZC_API_TOKEN` | 开发者中心 PAT，用于自动建应用、上传 LPK、提交审核 |

## 本地打包（不发布）

```bash
lzc-cli project build      # 产出 dist/workavera.lpk（镜像地址需手动同步）
```

> 正式发版不要用本地构建：镜像地址与版本号由 Action 统一处理，避免 manifest 与镜像不一致。
