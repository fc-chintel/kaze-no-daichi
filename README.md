# 風の大地 — PWA / GitHub Pages 公開手順

崖を登り空を滑空する、オリジナルのオープンワールド探索ゲーム。
このフォルダはそのまま GitHub Pages にアップすれば PWA（インストール可能・オフライン動作）として公開できます。

## フォルダ構成
```
index.html              ゲーム本体（PWAタグ・SW登録込み）
manifest.webmanifest    アプリ情報（名前・アイコン・全画面表示）
sw.js                   Service Worker（オフラインキャッシュ）
icons/                  アプリアイコン一式（剣モチーフ）
```
すべて相対パス（./）で組んであるため、`username.github.io/リポジトリ名/` のような
サブパス配信でもそのまま動きます。

## 公開のしかた（最短）
1. GitHub で新しいリポジトリを作る（例：`kaze-no-daichi`）。
2. このフォルダの中身を **すべて** その直下にアップロードする
   （index.html がリポジトリの一番上に来るように）。
3. リポジトリの **Settings → Pages** を開く。
4. **Build and deployment → Source** を「Deploy from a branch」にする。
5. **Branch** を `main` ／ フォルダを `/ (root)` にして **Save**。
6. 1〜2分待つと `https://ユーザー名.github.io/kaze-no-daichi/` で公開される。

### コマンドで上げる場合
```bash
cd このフォルダ
git init
git add .
git commit -m "風の大地 PWA"
git branch -M main
git remote add origin https://github.com/ユーザー名/kaze-no-daichi.git
git push -u origin main
```
そのあと上記 3〜6 の Pages 設定を行う。

## スマホへのインストール
- **iPhone (Safari)**：共有ボタン → 「ホーム画面に追加」
- **Android (Chrome)**：メニュー → 「アプリをインストール」／自動で表示されるバナーから追加

ホーム画面アイコンから全画面で起動し、一度開けばオフラインでも遊べます。
セーブ（つづきから・強化・宝箱）はブラウザ／アプリ内に保存されます。

## 更新のしかた
ゲームを直したら index.html を差し替え、**sw.js の `const CACHE = 'kaze-no-daichi-v1'`
の番号を v2, v3… と上げて** push してください。番号が変わると古いキャッシュが破棄され、
次回起動時に新しい版が読み込まれます。

## 注意
- GitHub Pages は HTTPS 配信なので Service Worker が有効になります。
- `file://` で index.html を直接開くと SW は無効（PWA化されません）が、ゲーム自体は動きます。
