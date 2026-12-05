# Go
1. ```
   sudo apt update
   ```
1. ```
   sudo apt install golang-go
   ```

# Protocol Buffers
1. ```
   sudo apt install protobuf-compiler
   ```

# Protocol Buffers用Goプラグイン
1. ```
   go install google.golang.org/protobuf/cmd/protoc-gen-go@v1.28
   ```
1. ```
   go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@v1.2
   ```
1. `~/.bash_profile`に以下を追加
    * ```
      export PATH="$PATH:$(go env GOPATH)/bin"
      ```

# Node.js
1. ```
   sudo apt install curl
   ```
1. ```
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
   ```
    - `curl`でシェルスクリプトを取得し、それをパイプで`bash`に標準出力して実行している
      - `-o <ファイル名>`は取得した内容をファイルに保存する
      - `-o -` `-o-`は取得した内容を標準出力する
      - `curl`で「インストール用のシェルスクリプト」を文字列として出力するシェルスクリプトを実行している
      - パイプは前のコマンドの標準出力を次のコマンドに標準入力として渡す操作
1. `~/.bashrc`に追加されたnvmのパスを`~/.bash_profile`にコピー
1. ```
   nvm install --lts
   ```

参考
- [WSL 2 上で Node.jis を設定する | Microsoft Learn](https://learn.microsoft.com/ja-jp/windows/dev-environment/javascript/nodejs-on-wsl)

# Docker Engine

1. 
   ```
   sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc docker-buildx podman-docker containerd runc | cut -f1)
   ```

2. 
   ```
   # Add Docker's official GPG key:
   sudo apt update
   sudo apt install ca-certificates curl
   sudo install -m 0755 -d /etc/apt/keyrings
   sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
   sudo chmod a+r /etc/apt/keyrings/docker.asc

   # Add the repository to Apt sources:
   sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
   Types: deb
   URIs: https://download.docker.com/linux/ubuntu
   Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
   Components: stable
   Architectures: $(dpkg --print-architecture)
   Signed-By: /etc/apt/keyrings/docker.asc
   EOF

   sudo apt update
   ```

3. 
   ```
   sudo systemctl status docker
   ```

4.
   ```
   sudo docker run hello-world
   ```

参考
- [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

# Python
1. ```
   sudo apt update
   ```
1. ```
   sudo apt install python3
   ```