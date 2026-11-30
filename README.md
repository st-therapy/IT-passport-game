# IT Passport Quest

スマートフォンのブラウザーで遊べる、ITパスポート学習クイズです。

## 起動

`it_passport_game/index.html` をブラウザーで開きます。サーバーや追加ソフトは不要です。

## GitHub Pagesで公開

このリポジトリは `main` ブランチへの push 後、GitHub Actions で `it_passport_game` の内容を GitHub Pages に公開する設定です。GitHub のリポジトリ設定で **Settings → Pages → Build and deployment → Source** を **GitHub Actions** にします。初回のワークフローが完了すると、Actions の `Deploy to GitHub Pages` ジョブに公開 URL が表示されます。

SSHでpushする場合は、SSH鍵をGitHubアカウントに登録したうえで、リポジトリのSSH URLをremoteに設定します。

## 学習履歴

回答回数、正解数、不正解数、連続正解数、最終回答日時はブラウザーの `localStorage` に問題IDごとに保存します。同じ端末・同じブラウザーで再訪すると続きから出題頻度に反映されます。ブラウザーのデータを消去すると履歴も消えます。

問題は既存の15問と、過去問で頻出する45テーマを元にした練習問題135問で構成しています。公式公開問題の原文をそのまま収録したものではありません。
