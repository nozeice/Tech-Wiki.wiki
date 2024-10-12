# rootユーザのパスワードを変更する
1. `sudo -s`
1. ログインしていたユーザのパスワードを入力
1. `passwd`

`sudo -s`と`sudo su`はほぼ同じ

suだとログインしていたユーザではなくrootユーザのパスワードを求められる

参考
- [sudo su とかしてる人はだいたいおっさん](https://zenn.dev/tmtms/articles/202105-sudo-su)
- [Windows11のWSL2でrootユーザーのパスワードを再設定する](https://www.konosumi.net/entry/2022/06/12/154745)

# apt-getとapt
ほぼ同じ

`apt`のほうが新しいので基本`apt`でいい

`sudo apt update`をしてから`sudo apt install xxx`

参考
- [重要なのに忘れがちなapt関係のコマンドのメモ](https://qiita.com/karaage0703/items/f01db1cf49b151022b7c)

# プロンプトの表記
`[study@localhost ~]$`は`[ユーザー名@ホスト名 カレントディレクトリ]`を表す。

最後の記号は、一般ユーザーで実行している場合は`$`、rootユーザーで実行している場合は`#`が表示される。

参考
- [Linuxのシェルとコマンドプロンプトを理解しよう：“応用力”をつけるためのLinux再入門（4）（2/2 ページ） - ＠IT](https://atmarkit.itmedia.co.jp/ait/articles/1603/02/news016_2.html)