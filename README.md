# 训练计划 PWA

这是一个可部署到 GitHub Pages 的离线训练计划应用。

## 文件说明

- `index.html`: 应用主页面
- `manifest.json`: PWA 安装配置
- `sw.js`: 离线缓存 Service Worker
- `icons/`: App 图标
- `.nojekyll`: 让 GitHub Pages 原样发布静态文件

## GitHub Pages 部署

1. 在 GitHub 新建一个公开仓库，例如 `fitness-plan`.
2. 上传本文件夹内所有文件到仓库根目录。
3. 进入仓库 `Settings` -> `Pages`。
4. Source 选择 `Deploy from a branch`。
5. Branch 选择 `main`，目录选择 `/root`。
6. 保存后等待 1-3 分钟。
7. 打开 GitHub Pages 给出的 HTTPS 地址。
8. 手机上用浏览器打开该地址，然后添加到主屏幕。

## 数据

训练记录保存在手机浏览器本地。换手机或清浏览器数据前，先在应用里导出 JSON。
