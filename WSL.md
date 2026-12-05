# インストール
1. PowerShellで `$ wsl --install` を実行
1. PC再起動
1. WSLを起動（自動で立ち上がる）
1. ユーザ名とパスワードを入力してデフォルトユーザを作成

参考
- [WSL を使用して Windows に Linux をインストールする方法](https://learn.microsoft.com/ja-jp/windows/wsl/install)

# WSLでVSCodeを使う
1. WSLではなくWindowsにVSCodeをインストール
1. WSL上のファイルを作りたいフォルダで `$ code .` を実行

# WSLにDocker Engineをインストールする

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