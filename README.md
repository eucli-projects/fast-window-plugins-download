# fast-window-plugins-download

FastWindow 应用商店纯静态索引仓库。

- 本仓库**不再存放任何 GitHub Release 二进制成品**，也不包含任何发布工作流代码，仅维护 `catalog.json` 静态索引。
- 宿主与所有 FastWindow 应用的成品均发布在各自源码仓库的 GitHub Releases，`catalog.json` 中的下载地址直接指向各源码仓库。
- 索引由三层云端发布体系中的 **FastWindow 领域发布中枢** [`eucli-projects/fast-window-release-workflows`](https://github.com/eucli-projects/fast-window-release-workflows)（运行时动态拼装通用核心层 [`eucli-projects/release-workflows`](https://github.com/eucli-projects/release-workflows)）在宿主或各应用源码仓库手动触发发布流程时原子更新。
