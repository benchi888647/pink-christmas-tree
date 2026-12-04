# 粉色梦幻 3D 圣诞树（手机升级版）

本版本以原作者 electronicminer 的 `christmas_tree_touch&gesture.html` 为基础，新增粉色梦幻主题与手机布局优化。原作者的 Three.js 3D 粒子、MediaPipe 手势识别、粒子聚散、照片展示和触屏模式逻辑均予以保留。

## 功能
- 3D 粒子圣诞树与持续旋转、飘雪效果
- 摄像头手势：张开手掌进入粒子散开模式，握拳回到树形，捏合聚焦照片
- 上传手机照片（可多选），照片以相框形式展示
- 触屏拖动、底部模式按钮（树形 / 粒子散开 / 照片聚焦）
- 粉色、玫瑰金与深紫色主题；适配 iPhone 安全区域和窄屏
- 默认不再尝试扫描不存在的本地 `images` 文件夹；照片由用户主动上传

## 本地预览
由于项目使用 ES Modules，不能通过直接双击 HTML 文件运行。可用任意静态服务器，例如在此文件夹运行：

```bash
python3 -m http.server 8000
```

然后在浏览器打开 `http://localhost:8000`。

## 发布到 GitHub Pages
1. 在 GitHub 新建一个 Public 仓库（例如 `pink-dream-christmas`）。
2. 解压本 ZIP，将解压后文件夹中的所有内容上传到仓库根目录。确保 `index.html` 位于仓库根目录，而不是多套一层文件夹。
3. 进入仓库 **Settings → Pages**。
4. 在 **Build and deployment** 中选择 **Deploy from a branch**。
5. Branch 选择 `main`，目录选择 `/ (root)`，点击 Save。
6. 等待 GitHub Pages 部署完成，使用页面显示的网址访问。

## iPhone / 微信说明
- 建议在 Safari 中首次打开并允许摄像头权限；摄像头必须在 HTTPS 页面或 localhost 环境下运行。
- 微信内置浏览器的摄像头授权行为受 iOS/微信版本影响。如果微信中无法授权，请点右上角菜单选择 Safari 打开。
- 即使不启用摄像头，也可以用底部三个按钮切换树形、粒子散开和照片聚焦模式，并可触摸拖动场景。
- 照片由浏览器本地读取并用于当前页面展示，不会自动上传到服务器；刷新页面后需重新选择。

## 依赖与网络
Three.js、MediaPipe Tasks Vision、Font Awesome 等依赖仍由原项目使用的 CDN 加载。首次打开需要网络连接。摄像头手势功能还需下载 MediaPipe 模型文件。

## 原作者与许可
原项目： https://github.com/electronicminer/gesture-Christmas_tree-3d_with_photo

本升级包保留原项目 `LICENSE` 文件及历史版本目录。原作者核心实现归原作者所有；本包的主题和移动端 CSS 修改为衍生改动。
