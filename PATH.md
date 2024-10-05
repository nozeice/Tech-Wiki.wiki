# PATHとは

# PATHを通す
## bash
1. $ vi ~/.bash_profile で.bash_profileを開くまたは新規作成
    * ~/はホームディレクトリ
    * .で始まるファイルは隠しファイル(ls -aで表示できる)
1. .bash_profile内にに export PATH="$PATH:通したいパス" を記述(例: export PATH="$PATH:~/path/bin/")
    * .bash_profileにコマンドを書くとログイン時に自動実行される