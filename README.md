# Shim-C.A.T（MeasSh Generator）

シム調整の測定表を作り、測定値から調整量・総シム量・判定を出すブラウザアプリです。配置やシム構成、公差の表も自分で作れます。

- 使う: https://shimcat.endowz1975.workers.dev/
- インストール不要。PC専用です。ホーム画面に追加すればオフラインでも使えます。

![Shim-C.A.T の画面](https://oreslab.endowz1975.workers.dev/img/shimcat.png)

## できること

- **測定表を作る**：X・Y・Z・径・幅の要素を選んで作成します。
- **配置（A/B）**による調整方向の違いに対応します。
- **Excel に書き出して**、記録に残せます。

## 作り方（開発者向け）

- ビルドは不要です。アプリ本体は `app/index.html` の1ファイル。
- 手元で確認: `py -m http.server 8080 --directory app` → http://localhost:8080/
- 公開（Cloudflare）: `npx wrangler deploy`（`app/` を配信）
- 中身を変えたら、`app/sw.js` の `VERSION` を上げてください（オフライン用の保存が入れ替わります）。

## ライセンス・クレジット

- コード: MIT License（`LICENSE`）
- Excel の書き出しには [xlsx-js-style](https://github.com/gitbrent/xlsx-js-style)（Apache-2.0、SheetJS がもと）を、使うときにネットから読み込んでいます。
- プログラムを書くのは、Anthropic 社の Claude 君に丸ごとぶん投げました。
