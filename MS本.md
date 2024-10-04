# MS開発・運用実践ガイド環境構築
## Go
1. $ sudo apt update
1. $ sudo apt install golang-go

## Protocol Buffers
1. sudo apt install protobuf-compiler

## Protocol Buffers用Goプラグイン
* $ go install google.golang.org/protobuf/cmd/protoc-gen-go@v1.28
* $ go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@v1.2