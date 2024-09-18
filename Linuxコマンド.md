# rootユーザのパスワードを変更する
1. $ sudo -s
1. ログインしていたユーザのパスワードを入力
1. $ passwd

$ sudo -s と $ sudo su はほぼ同じ

$ su だとログインしていたユーザではなくrootユーザのパスワードを求められる

参考
* [sudo su とかしてる人はだいたいおっさん](https://zenn.dev/tmtms/articles/202105-sudo-su)
* [Windows11のWSL2でrootユーザーのパスワードを再設定する](https://www.konosumi.net/entry/2022/06/12/154745)

# apt-getとapt
ほぼ同じ

aptのほうが新しい

updateしてから使う（$ sudo apt update または $ sudo apt-get update)

参考
* [重要なのに忘れがちなapt関係のコマンドのメモ](https://qiita.com/karaage0703/items/f01db1cf49b151022b7c)
