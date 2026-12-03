首次推送
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/你的用户名/你的仓库名.git
git push -u origin main

日常更新
git add .
git commit -m "更新说明"
git push

hugo本地运行
hugo server
hugo server -D//显示草稿
hugo server -D --disableFastRender //关闭快速渲染

默认地址：http://localhost:1313