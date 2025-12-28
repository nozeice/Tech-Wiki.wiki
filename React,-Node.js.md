# 基本用語
* React: JavaScriptのライブラリ
* Node.js: JavaScript実行環境。Webサーバを構築できる
* Next.js: Reactのフレームワーク。Node.jsをWebサーバとして使うことができる
* npm: Node.jsで用いられるパッケージマネージャー
* npx: パッケージをインストールせずに実行するツール。npmに付属している
* create-next-app: Next.jsのプロジェクトを作成するパッケージ

# プロジェクトの作成
`npx create-next-app@latest`

参考
* [React アプリの作成](https://ja.react.dev/learn/creating-a-react-app#nextjs-app-router)

# 開発モードでプロジェクトを起動
```
cd <作ったプロジェクト名>
npm run dev
```
ブラウザで`http://localhost:3000/`を表示する。

停止する際は`ctrl+c`。

# プロジェクトをReactチュートリアルに差し替える
参考: [チュートリアル：三目並べ](https://ja.react.dev/learn/tutorial-tic-tac-toe#setup-for-the-tutorial)
1. `src/index.js`をコピーし、`app/page.tsx`に張り付ける
1. `src/styles.css`をコピーし、`app/globals.css`に張り付ける

# `<div>`と`<>`の違い
- `<div>`: CSSでレイアウトを指定したい
- `<>`: DOMの階層を増やす必要はなく、return制約を満たすためにまとめたい