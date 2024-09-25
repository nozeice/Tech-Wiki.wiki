# インストール
1. PowerShellで $ wsl --install を実行
1. PC再起動
1. WSLを起動（自動で立ち上がる）
1. ユーザ名とパスワードを入力してデフォルトユーザを作成

これ以降はLinuxのコマンド操作と同じ

参考
* [WSL を使用して Windows に Linux をインストールする方法](https://learn.microsoft.com/ja-jp/windows/wsl/install)

# Python環境構築
1. $ sudo apt update
1. $ sudo apt install python3

# WSLでVSCodeを使う
1. WSLではなくWindowsにVSCodeをインストール
1. ExtentionsでRemote Developmentをインストール
1. WSL上のファイルを作りたいフォルダで $ code . を実行