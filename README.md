# Corokia Workflow

<a href="https://repo.calcit-lang.org/calcit-viewer/?repo=calcit-lang/calcit-corokia-workflow" target="_blank" rel="noopener noreferrer">在 Calcit Viewer 中浏览源码</a>（基于本模板创建新仓库后，请将链接中的 `?repo=<owner>/<repo>` 更新为你自己的仓库路径）

展示原 Corokia 示例源码的 Respo 页面。原运行时解释器已经退役，页面保留示例入口。

## 使用者注意

使用 Calcit 和 `@calcit/procs` 0.61.0，以及配套的 Respo 0.20.7 和 Respo UI 0.16.12。更新后重新安装依赖并构建；Respo 更新可能导致样式差异。

```bash
corepack enable
yarn install --immutable
caps --strict --ci
caps verify --toolchain
calcit --check-only
calcit fix --workflow strict --verify
yarn build
```

源码使用 `calcit.cirru`，生成的 `js-out/` 和 `dist/` 不提交。主分支推送按原路径部署前端；PR 仅构建，不部署到主站。
