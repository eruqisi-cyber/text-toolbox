# 文本小工具箱

一个无需注册、无需安装、无需服务器的中文文本处理网页。

## 功能
- 统计字符数、非空白字符数、词数和行数
- 清理每行首尾空格
- 压缩多余空格和空行
- 删除重复行
- 按字符顺序排序
- 英文字母大小写转换
- 一键复制处理结果

## 隐私
所有处理都在浏览器本地完成，不会把文本发送到服务器。

## 本地使用
下载 `index.html`，用浏览器打开即可。

## 发布到 GitHub Pages
1. 登录 GitHub，点击右上角 `+`，选择 `New repository`。
2. 仓库名称填写 `text-toolbox`，选择 `Public`，点击 `Create repository`。
3. 在仓库页面点击 `Add file` → `Upload files`。
4. 把 `index.html` 和 `README.md` 拖进去，点击 `Commit changes`。
5. 打开仓库的 `Settings` → `Pages`。
6. 在 `Build and deployment` 中，Source 选择 `Deploy from a branch`。
7. Branch 选择 `main`，文件夹选择 `/ (root)`，点击 `Save`。
8. 等待一两分钟，刷新 Pages 页面，找到生成的网站地址。

网站地址通常是 `https://你的用户名.github.io/text-toolbox/`。

## 许可
MIT License
