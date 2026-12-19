# sommerfeldvt

Sommerfeldのプロフィール、ソーシャルリンク、クリエイター活動をまとめた個人サイトです。

動画編集とゲーム開発をテーマに、イラストを使ったリンクボタンとMaterial You風の色彩・モーションを取り入れています。

ページ下部の音楽プレイヤーでは、曲名での検索、曲の選択、前後の曲への移動、シーク、利用可能な形式（OpusまたはMP3）のダウンロードができます。曲の一覧は `music/catalog.json` から読み込みます。

### GitHub Pagesへの公開

GitHub Pagesの設定で **Settings > Pages > Build and deployment > Source** を **GitHub Actions** に設定してください。`main` ブランチへのプッシュ後、`.github/workflows/deploy-pages.yml` がサイトを組み立てて自動で公開します。実行履歴には **GitHub Pages** ワークフローが表示されます。**pages build and deployment**（Jekyllを使う自動ワークフロー）が実行される場合は、公開元を **GitHub Actions** に切り替えてください。

ページの更新に使うファイル:

- `page/index.html` — ページの内容とリンク
- `page/styles.css`、`page/background.jpg` — デザインと背景
- `page/script.js` — 音楽プレイヤーなどの動作
- `assets/`、`pfpsommer/`、`sommerfeld/`、`backnight/` — プロフィール、SNS、プロジェクト画像
- `sommerfeld/linux/base.png` — Linuxプロジェクトのプレビュー画像

デプロイ時に必要なファイルがこれらのフォルダーから公開用ディレクトリへコピーされます。元のフォルダー構成はそのまま保たれるため、ページ更新時も各ファイルを元の場所で編集してください。


### GitHubから曲を追加する（リポジトリの複製不要）

リポジトリを複製したり、`script.js` を編集したりする必要はありません。

1. GitHubで `music/incoming/` フォルダーを開き、**Add file > Upload files** を選択します。
2. 音源とジャケットを同じファイル名でアップロードします。例: `曲名.opus` と `曲名.jpg`。ジャケットは `.jpg`、`.jpeg`、`.png`、`.webp` に対応しています。
3. `main` に直接コミットするか、ブランチにコミットしてからプルリクエストをマージします。

音源はFFmpegで読み込める形式であればアップロードできます。GitHub Actionsが音源をOpus（160 kbps）に変換し、MP3バックアップ（VBR品質3）と `music/catalog.json` を自動で作成します。各音源には、同じファイル名のジャケットが必要です。処理が完了すると、GitHub Pagesのデプロイも自動で実行され、プレイヤーに曲が追加されます。

音楽アップロードのワークフローにはリポジトリへの書き込み権限が必要です。`main` にブランチ保護が設定されている場合は、GitHub Actionsによるコミットを許可してください。再生・配布する権利を持つ音源とジャケットのみをアップロードしてください。

デプロイ成果物には実行ごとに異なる名前を付けているため、失敗した実行を再実行しても以前の成果物と衝突しません。

### プロジェクト

- [Kotori](https://sommervt.github.io/kotori/) — 開発中のオープンソース日本語学習アプリ（MIT License）
- [Sommer-Base-Linux](https://sommervt.github.io/Sommer-Base-Linux/) — CachyOS + Hyprland セットアップガイド
