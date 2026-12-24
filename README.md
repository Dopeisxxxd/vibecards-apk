# VibeCards Android APK

将 `vibecards.html` 打包成安卓 APK 的极简 WebView 工程，支持 GitHub Actions 云端自动编译。

## 使用步骤

1. 在 GitHub 新建一个仓库（例如 `vibecards-apk`）。
2. 将本目录所有文件上传 / 推送到仓库的 `main` 分支。
3. 打开仓库顶部的 **Actions** 页面，等待 `Build VibeCards APK` 运行完成（约 2 分钟，变成绿色对勾）。
4. 点进该次运行记录，在页面最底部的 **Artifacts** 区域下载 `VibeCards-APK`，解压出 `VibeCards.apk` 传到手机安装。

## 后续更新

- **只增删改单词**：直接编辑你的 Google 表格，打开 App 会自动同步，无需重新打包。
- **修改 App 界面或功能**：替换 `app/src/main/assets/index.html` 并推送到 GitHub，会自动编译新版 APK。
