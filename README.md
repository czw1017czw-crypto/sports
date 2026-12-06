# 排球·移动＋垫球 学练平台

## 源码文件

- index.html：从用户提供的本地文件原样复制，包含页面 HTML、CSS、JavaScript、课时数据、内嵌云服务 SDK 和二维码库。
- .nojekyll：GitHub Pages 静态部署标记。
- README.md：部署说明。

无需安装 Node.js、npm 或执行构建命令。直接部署 index.html 即可。

## 按当前 GitHub 上传页面操作

1. 将本目录的 index.html 拖入仓库上传框，放在仓库根目录；文件名保持 index.html。也可以同时上传 .nojekyll 和 README.md。
2. 点击页面底部的 Commit changes（提交更改），提交到 main 分支（或你的实际默认分支）。
3. 打开仓库 Settings（设置）→ Pages。
4. 在 Build and deployment 中，将 Source 设为 Deploy from a branch。
5. Branch 选择刚才提交文件的分支，目录选择 /(root)，点击 Save。
6. 等 GitHub Pages 部署成功，打开 Pages 设置页显示的网站链接。
7. 进入教师端：在网站链接末尾加 #teacher；学生端加 #student。

注意：#teacher 是网址中的角色入口，不是文件名的一部分。

GitHub 官方说明：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## 原页面的服务和数据依赖

本文件保留原有 WorkBuddy 云服务配置。班级账号登录、云端同步和视频云存储依赖原云服务；将 HTML 上传到 GitHub 不会迁移云数据库或云端视频，也不会自动配置云服务的跨域与登录回调权限。此交付未验证 GitHub 域名下的云端功能。

浏览器本机保存的名单、成绩、知识结构图和视频等数据不会随源码文件一起复制。通过新域名访问时，浏览器会使用该域名自己的本地存储；需要通过原页面提供的导入/导出功能或重新导入素材恢复本机数据。

## 文件说明

交付的 index.html 与原文件逐字节一致，未修改页面功能。原源码是单文件网页，没有另附的 npm 工程或服务端源码。ZIP 压缩包请先解压，再上传里面的文件；不要把 ZIP 作为网页入口上传。