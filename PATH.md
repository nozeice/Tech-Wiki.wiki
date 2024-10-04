# PATHとは

# PATHを通す
1. $ vi ~/.bash_profile で.bash_profileを開くまたは新規作成
    * ~/はホームディレクトリ
    * .で始まるファイルは隠しファイル(ls -aで表示できる)
1. .bash_profileに export PATH="$PATH:通したいパス" を記述(例: export PATH="$PATH:~/path/bin/")
    * .bash_profileにコマンドを書くとログイン時に自動実行される
    * exportで設定される環境変数はプロセス環境変数(プロセス終了時に削除される)
    * 実行時に毎回exportすることで疑似的に永続化している 