# MYS · A Little Love Story — GitHub Pages 部署包

## 文件
- `index.html`：MYS V3.5 手机网页入口
- `.nojekyll`：让 GitHub Pages 按静态文件原样发布

## 发布
1. 将本文件夹内的文件上传到 GitHub 仓库根目录
2. 打开仓库 Settings → Pages
3. Build and deployment → Source 选择 Deploy from a branch
4. Branch 选择 `main`，目录选择 `/(root)`，点击 Save
5. 等待部署完成，在 Pages 页面打开生成的 HTTPS 地址

## 背景音乐
网页代码引用同目录下的 `LoveStory.mp3`。
请仅在你拥有公开网页播放/传播授权时，将获授权的音频文件放在本目录并命名为 `LoveStory.mp3`，再一并上传。
当前部署包不包含商业录音文件。
iPhone Safari 可能拦截未经用户交互的有声自动播放；网页会在首次自然触摸时再次尝试播放。

## 重要说明
- GitHub Pages 是公开网站，任何获得网址的人都能访问
- 当前 `?view=admin` 仍是本地演示状态，不会把她在另一台手机上的选择实时发送给你的华为手机
- 若要实现真实通知，需要再接入一个实时后端，再把 NFC 写入最终网址
