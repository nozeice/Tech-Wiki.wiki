# 環境構築
## Go
1. `sudo apt update`
1. `sudo apt install golang-go`

## Protocol Buffers
1. `sudo apt install protobuf-compiler`

## Protocol Buffers用Goプラグイン
1. `go install google.golang.org/protobuf/cmd/protoc-gen-go@v1.28`
1. `go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@v1.2`
1. `~/.bash_profile`に以下を追加
    * `export PATH="$PATH:$(go env GOPATH)/bin"`

## Node.js
1. `sudo apt install curl`
1. `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash`
    - `curl`でシェルスクリプトを取得し、それをパイプで`bash`に標準出力して実行している
      - `-o <ファイル名>`は取得した内容をファイルに保存する
      - `-o -` `-o-`は取得した内容を標準出力する
      - `curl`で「インストール用のシェルスクリプト」を文字列として出力するシェルスクリプトを実行している
      - パイプは前のコマンドの標準出力を次のコマンドに標準入力として渡す操作
1. `~/.bashrc`に追加されたnvmのパスを`~/.bash_profile`にコピー
1. `nvm install --lts`

参考
- [WSL 2 上で Node.jis を設定する | Microsoft Learn](https://learn.microsoft.com/ja-jp/windows/dev-environment/javascript/nodejs-on-wsl)

## Docker
https://docs.docker.jp/desktop/windows/wsl.html