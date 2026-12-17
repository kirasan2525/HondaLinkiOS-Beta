# HondaLink iOS Beta — SideStore 配布用

このリポジトリはHondaLink iOS BetaのSideStore配布メタデータ専用です。アプリのソースコードや車両診断データは置きません。

## SideStore source

`apps.json` をSideStoreのソースURLとして登録します。

現時点では署名・配布可能なIPAがまだ登録されていないため、アプリ一覧は空です。IPAを公開し、実際のバージョン番号・配布URL・ファイルサイズを確認してから `apps.json` に追加します。

## 注意

SideStoreは更新の検出とインストール操作を支援しますが、ユーザー操作なしの完全なバックグラウンド自動インストールを保証するものではありません。無料Apple Accountでの署名は通常7日間の有効期限があります。
