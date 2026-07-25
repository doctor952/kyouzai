# 共通教材メーカー（GitHub Pages版）

サーバーやGoogle APIを使わず、ブラウザだけで動作する四択クイズ作成ツールです。

## 公開方法

1. GitHubで新しいリポジトリを作成します。
2. このフォルダの `index.html` をリポジトリ直下へアップロードします。
3. リポジトリの **Settings → Pages** を開きます。
4. **Build and deployment** の Source を **Deploy from a branch** にします。
5. Branch を `main`、フォルダを `/(root)` にして保存します。
6. 表示されたGitHub PagesのURLを開きます。

## 使い方

1. Google Sheetsから8列のTSVデータをコピーして貼り付けます。
2. 「児童用URLをコピー」を押します。
3. コピーされたURLをGoogle Classroomなどで共有します。
4. 児童がURLを開くと、編集画面を表示せずクイズが始まります。

## データの扱い

- クイズデータはサーバーへ保存されません。
- クイズデータは圧縮され、共有URLの `?q=` 内に入ります。
- URLを知っている人はクイズ内容を復元できます。個人情報や秘密情報は入力しないでください。
- URLが長すぎる場合は、問題数、解説、画像URLを減らしてください。

## 推奨ブラウザ

最新版のGoogle ChromeまたはMicrosoft Edgeを推奨します。
古いブラウザでは圧縮を使わずにURLを作成するため、URLが長くなる場合があります。
