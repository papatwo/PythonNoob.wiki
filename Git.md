individual代码管理常用命令
```
git status
git diff
git add
git status
git commit
```

更新代码push前
```
git status
git add
git dc #看commit了什么东西
git commit
```

pull之后看diff
```
git pull
git diff HEAD^
```

看不同commit之间的diff
```
git diff  <commit id> <commit id>
```

不同的diff
```
git diff # 显示编辑后文件与编辑前文件之间的差异

git diff -–cached # 显示索引文件（编辑文件？）与git仓库之间的差异

git diff HEAD # 显示工作目录（本地）与git仓库（网上）之间的差异
```