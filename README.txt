# Metacritic取得テスト

## 目的
GitHub Pages上のブラウザからMetacriticの非公式公開JSONエンドポイントへ接続し、
ゲーム検索・Metascore・User Scoreを取得できるか確認するためのテストです。

## GitHubへの配置
1. リポジトリ `game-review-search` を開く
2. Add file → Upload files
3. ZIPを解凍し、中の `index.html` をアップロード
4. Commit changes
5. Settings → Pages → Deploy from a branch → `main` / `/ (root)` を選択して保存
6. 公開されたGitHub PagesのURLをiPhoneのSafariで開く

## テスト
初期入力の「Elden Ring」のまま「Metacriticを検索」を押す。
検索候補が出たら該当タイトルを選択する。
MetascoreとUser Scoreが表示されれば接続成功。

## 注意
- Metacriticの公式APIではなく、公開されている非公式エンドポイントを使う技術検証です。
- CORSやアクセス制限で失敗する場合があります。その場合はGitHub Pages単独では取得できず、中継サーバー等が必要です。
- このテスト用のキーはMetacriticのWebフロントエンドに埋め込まれている公開キーの例です。個人情報やユーザーアカウントのキーではありません。Metacritic側で変更される可能性があります。
- 継続利用の可否・利用規約上の扱いは別途確認が必要です。
