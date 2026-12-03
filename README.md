# fancyfei.github.io

个人站点的发布仓库。

- 内容与站点配置在 [fancyfei/techworld](https://github.com/fancyfei/techworld)，本仓库只负责构建产物和发布。
- 发布方式：Actions → 「发布站点」→ Run workflow，手动触发。
- 构建流程：拉取 techworld → `npm ci` → `npm run build` → 部署到 GitHub Pages。

站点地址：https://fancyfei.github.io/
