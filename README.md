# 元素記号・化学式カード

中学生向けの暗記用フラッシュカード（スマホブラウザ・単一HTML・サーバなし）。
赤シートのように「答えを隠して → タップで少しずつ開く」だけの学習加速ツールです。クイズ形式ではありません。

- 仕様の正本: [`SPEC.md`](SPEC.md)
- データ（唯一の編集箇所）: [`data/cards.csv`](data/cards.csv)
- 別ページ **中2理科A テスト対策カード**（`/chu2/`）: 用語 [`data/chu2-terms-2026-vol3.csv`](data/chu2-terms-2026-vol3.csv)（section/description/term を使用・kubun/source/note は表示しない）＋イオン式 [`data/ions.csv`](data/ions.csv)（電荷は `Ca^2+` `SO4^2-` のように `^` の後ろ）。向きは用語・イオン式で別設定。保存キー・SW キャッシュはトップと別。詳細は SPEC §8.5
- 別ページ **中1理科A テスト対策カード**（`/chu1/`）: 用語のみ [`data/chu1-terms-2026.csv`](data/chu1-terms-2026.csv)（中2と同じ列・同じ仕組み。元素記号・化学式カードとは別ページ）。保存キー `kagaku-chu1-v1`
- 別ページ **中1理科A テスト対策カード（力と圧力）**（`/chu1-force/`・2026-11-27）: 用語のみ [`data/chu1-force-2026.csv`](data/chu1-force-2026.csv)（/chu1/ と同じ列・同じ仕組み）。保存キー `kagaku-chu1force-v1`。詳細は SPEC §8.6
- 別ページ **中2理科A テスト対策カード（力と運動）**（`/chu2-force/`・2026-11-30）: 用語のみ [`data/chu2-force-2026.csv`](data/chu2-force-2026.csv)。保存キー `kagaku-chu2force-v1`。/chu2/（化学）とは別ページ

## 使い方（学習者）

1. 出題範囲（試験範囲セット／元素記号 Lv1〜5／化学式 Lv1〜4）を選んで「はじめる」
2. 問題の面をタップ → 答えが1単位ずつ開く（ヒント）／答えの面をタップ → 全部出る／もう一度タップか左スワイプ → 次へ
3. 右スワイプで前へ戻れる（押し直しもできる）
4. 「頻度調整」（はじめはON）では「覚えた」を押したカードが出にくくなり、2回続けて押すと出なくなる。押さずに進むと元に戻る。試験前はOFFにすると全部出る。出なくなったカードはトップの「一覧」から1枚ずつ戻せる

進捗は端末（localStorage）にだけ保存されます。サーバもログインもありません。

## リストを変える（管理者）

```sh
# 1) data/cards.csv を編集する（category,level,name,symbol,note）
#    試験範囲などの名前つきセットは data/sets.csv（set,category,level,symbol／レベル丸ごと or 個別カード）
#    または owner 書式のテキストから変換して追記:
node tools/import-list.js 化学式 新しいリスト.txt --append

# 2) テスト → 検証・ビルド → GitHub へ push（＝GitHub Pages に公開）を1コマンドで。先に commit しておく
npm run ship
```

- カードIDは `category:name:symbol` の内容ベース。行の並べ替え・追加・削除で学習履歴は壊れません
- 元素記号の誤字（実在しない記号）、括弧の不一致、重複行はビルド前に機械的に弾かれます
- 生徒側への反映は「次の次の起動」（Service Worker の stale-while-revalidate）
- 公開URL: GitHub Pages https://torao-cos.github.io/kagaku-card/ （中2理科Aは末尾に `chu2/`）。Cloudflare https://kagaku-card.pages.dev/ は配布済みの中1用として残すが更新しない（`npm run deploy` は通常使わない）

## 開発

```sh
npm test          # エンジンの決定論テスト（tokenizer / 統合 / 卒業 / クールダウン / 重み）
npm run build     # docs/ と docs/chu2/ を生成（検証NGなら生成しない・GitHub Pages が /docs を配信）
npm run serve     # http://localhost:8787/ と http://localhost:8787/chu2/ でローカル確認
```

構成: `src/engine.js`（純関数エンジン）／`src/app.html`（UIテンプレート）／`src/sw.js`／`build.js`／`tools/`

## ライセンス

MIT。元素記号・化学式は事実情報で著作権の対象ではありません。
