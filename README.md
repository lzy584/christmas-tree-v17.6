# christmas-tree v17.6

一棵由 Canvas 粒子组成的圣诞树：会缓慢自转，树顶金星呼吸，雪在夜色里落下。

## 在线预览

部署到 GitHub Pages 后访问：

```
https://<你的用户名>.github.io/christmas-tree-v17.6/
```

## 交互

- 拖动画面：手动旋转圣诞树（松手后保留一点惯性）
- 滚轮：缩放，范围约 0.72×–1.45×
- 右上角三个按钮：声音开关、飘雪开关、灯色切换（暖金 / 冰蓝 / 松绿）

## 说明

- 单文件、无构建、无依赖；字体从 `miaoda.feishu.cn` 自托管镜像加载，加载失败也会回退到系统字体。
- 音效由原生 Web Audio 合成（铃儿响叮当旋律），必须点「声音」按钮才会播放，默认静音；窄屏（≤560px）隐藏音频入口。
- 尊重系统「减少动效」偏好：开启后画面静止为稳定构图，音效同时关闭。
- `index.html` 是 GitHub Pages 的入口文件，内容与 `christmas-tree-v17.6.html` 完全一致。

## 本地打开

直接双击 `index.html` 即可，不需要本地服务器。

## 目录

```
christmas-tree-v17.6.html   源文件（交付版）
deploy/index.html           Pages 入口（同内容）
deploy/README.md            本文件
deploy/.nojekyll            关闭 Jekyll 处理
deploy-github.ps1           用 GitHub API 建仓库、上传并开启 Pages
```

## 用脚本部署

在项目根目录执行，按提示输入 token（不会落盘）：

```powershell
pwsh -File .\deploy-github.ps1 -User 你的用户名 -Repo christmas-tree-v17.6
```

Token 权限：Classic 勾选 `repo`；Fine-grained 只授权「新建仓库 + 该仓库 Contents 读写 + Pages 读写」即可。部署完成后建议到 GitHub 设置里删除这个 token。
