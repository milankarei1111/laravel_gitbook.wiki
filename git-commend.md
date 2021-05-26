
1. git設定
  *  `git config --list` 查詢設定
  *  `git config --global user.name "USERNAME"` 使用者姓名
  *  `git config --global user.email 123@gmail.com` 使用者帳號

2. git 指令
  *  git pull origin <branch>
  *  git branch -a  
  *  git checkout -b <new-branch-name>  (遠端拉分支至本端)
  *  git checkout -t <remote_branch> (如此便會自動建立一個與遠端同名的local branch，並以此local branch追蹤remote branch)
  *  git push origin <branch>
  *  sudo git remote update origin --prune 更新遠端分支清單 並刪除過時branch(--prune)
  *  git clean -d -n (查看Untracked files檔案 位於changes區)
  *  git clean -d -f (刪除Untracked files檔案 位於changes區)
  *  git stash save (可以省略 save。也可以在 save 之後加入欲顯示的訊息)
  *  git stash list (顯示暫存清單)
  *  git stash pop (可復原到最新的操作。指定stash ID （如：stash@{1} ），則可以復原特定的操作。)
  *  git stash drop (可刪除最新的操作。若指定stash ID （如：stash@{1} ），則可以刪除特定的操作。)

