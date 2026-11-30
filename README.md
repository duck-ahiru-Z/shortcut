# ショートカットキー検定

Windows / Macのショートカットキーを、知識問題と実務シミュレーターで確認するIBT試験アプリです。Next.js、React、TypeScript、Firebaseを利用します。

HTML版の [shortcutkey-exam](https://github.com/duck-ahiru-Z/shortcutkey-exam) とは別の実装です。

## 主な機能

- OSと級を選んで知識試験・実務試験を受験
- ブラウザやOffice風の操作画面、仮想キーボードを使った出題
- 採点、回答の振り返り、合格証書の表示・出力
- 試験結果の保存、管理画面での問題・結果の確認

級の基本設定は `config/grades.ts`、実際に開始する試験の構成・問題取得・採点は `actions/exam.ts` を確認してください。すべてのOS・級が常に同じ公開状況とは限らないため、画面上で受験可能なものを利用します。

## ローカル開発

Node.js 20.9以上とnpmを用意し、リポジトリのルートで実行します。

```sh
npm ci
npm run dev
```

http://localhost:3000/ を開きます。終了は Ctrl+C です。必要な外部サービスの設定は以下を参照してください。

```sh
npm run lint
npm run build
npm start
```

`npm start` はビルド後に実行します。

## 環境変数

`.env.local` に開発用Firebaseの設定を保存します。

- `NEXT_PUBLIC_FIREBASE_API_KEY`
- `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN`
- `NEXT_PUBLIC_FIREBASE_PROJECT_ID`
- `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET`
- `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID`
- `NEXT_PUBLIC_FIREBASE_APP_ID`
- `NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID`

サーバー側では `SECRET_KEY` を試験データの署名、`ADMIN_PASSWORD` を管理ログインに使用します。自分の環境用の値を設定し、クライアント公開用の `NEXT_PUBLIC_` 変数には入れないでください。

Firestoreの試験構成・問題と試験結果を利用します。コードには一部の同梱問題へのフォールバックもありますが、Firebaseを含む本番同等の動作を保証するものではありません。Firestoreのルールは別途管理してください。

## ブラウザテスト

既存のPlaywrightテストはWindowsの公開知識級、Macの公開知識級（4・5級）、Windows / Macの実務級、仮想キーボード、30分制限、モバイル表示などを対象にしています。

```sh
npx playwright install chromium
npx playwright test
```

5級のファイルだけを実行する場合:

```sh
npx playwright test tests/5kyu.spec.ts
```

`playwright.config.ts` がlocalhost:3000で開発サーバーを起動します。既存のサーバーを再利用する場合もあります。テストの送信者名は `Codex テスト` で、設定したFirestoreに試験記録が書き込まれる場合があるため、開発用の接続先を使ってください。失敗時のスクリーンショット・トレースは `test-results/` に残ります。

## 主な構成

- `app/`: 受験案内、試験、結果、管理画面等のルート
- `components/exam/`: 試験画面、仮想キーボード、合格証書
- `components/exam/mocks/`: 実務試験の操作画面
- `actions/exam.ts`: 問題取得、署名、採点、結果保存
- `actions/admin.ts`: 管理操作
- `lib/firebase.ts`: Firebase初期化
- `config/grades.ts`: 級の基本設定
- `tests/`: Playwrightテスト

本物の受験者の氏名・回答・結果、`.env.local`、管理パスワード、署名鍵はGitに追加しないでください。
