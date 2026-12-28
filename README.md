# Mandala Action Tracker（GitHub完結版）

旧GAS版 v1.3.0（FRIDAY作成）を、GASに依存しないWebアプリとして再構築したもの。
画面はGitHub Pages、データは非公開リポジトリの `data.json` に保存する。

## 構成

- 画面（このリポジトリ）: `index.html` 単一ファイル。GitHub Pagesで公開する
- データ（非公開リポジトリ）: `yunagayoshi/mandala-action-tracker-data` の `data.json`
- 認証: Fine-grained PAT（対象はデータリポジトリのみ、Contents: Read and write）。
  トークンは各端末のlocalStorageにのみ保存し、コードには埋め込まない

## セットアップ

1. 非公開リポジトリ `mandala-action-tracker-data` を作成する（README付きで初期化し、`main` ブランチを作る）
2. この `index.html` を公開用リポジトリに置き、GitHub Pagesを有効化する
3. GitHub → Settings → Developer settings → Fine-grained tokens でトークンを発行する
   - Repository access: Only select repositories → `mandala-action-tracker-data`
   - Permissions: Contents を Read and write
4. アプリの「データ・設定」タブにトークンを貼り付けて「保存して接続」
   （端末ごとに設定する。未設定の間はローカル試用モードでlocalStorage保存）

## 既存データの移行

旧スプレッドシートの Mandalas / Periods / Actions シートをそれぞれCSVで書き出し、
アプリの「データ・設定」タブからまとめて選択してインポートする。
JSON（アプリ形式／シート形式）も可。既存IDのデータはスキップされる。
旧GASアプリとスプレッドシート自体は変更しない。

## 仕様（旧版から維持）

- 9x9曼荼羅。中央が目標、中央ブロック周囲8セルが達成要素で外側ブロック中央へ自動同期
- 行動セル64個。記録時に1セル（1点）または2セル（各0.5点）を選択
- 行動セル内容の変更で、そのセルに連携した過去記録の連携を解除（記録は残る）
- 実行期間ごとに記録・集計。実施日は期間内のみ
- 得点: バランス係数（1点目100%、2点目以降は同ブロックの進み具合で20〜100%）、
  ブロックボーナス（活動3〜8セルで10/20/30/40/50/75%）、ブロック完成+8、
  中央ボーナス（活動3〜8ブロックで15/30/45/60/75/100%）、曼荼羅完成+20
- ヒートマップ着色、実行期間別ランキング、全期間累計表示

## 同期の仕組み

- 保存はGitHub Contents APIで `data.json` を更新（blob sha付き）
- 競合（409/422）時は最新を再読込し、ID単位でマージ（手元の変更優先）して再試行する
- 端末内にはキャッシュを持ち、オフラインでも表示できる（保存は接続回復後の操作で同期）

## 注意

- トークンには有効期限がある。切れたら再発行して設定し直す
- データリポジトリは必ず非公開にする（公開すると記録が誰でも読める）
- バックアップは「データ・設定」タブからJSON/CSVを書き出せる
