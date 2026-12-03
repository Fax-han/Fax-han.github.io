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
hugo.exe 在上级目录，未加入 PATH，需带路径运行（在 myblog 目录下执行）：
E:/hugo_extended_0.152.2_windows-amd64/hugo.exe server
E:/hugo_extended_0.152.2_windows-amd64/hugo.exe server -D    //显示草稿
E:/hugo_extended_0.152.2_windows-amd64/hugo.exe server -D --disableFastRender    //关闭快速渲染

不想带路径的话，把 hugo.exe 所在目录 E:\hugo_extended_0.152.2_windows-amd64 加入系统环境变量 PATH，然后就能直接用：
hugo server
hugo server -D

默认地址：http://localhost:1313