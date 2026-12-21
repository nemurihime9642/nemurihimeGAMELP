# 眠り姫 LP（Claude向けメモ）

配信者「眠り姫」のランディングページ。素のHTML/CSS（ビルドなし）。

## 進め方
- オーナーはLP制作に慣れていない。返答は日本語で、専門用語を避けてやさしく、一つずつ説明する。
- 変更したらスクリーンショットで見た目を確認してから、コミットして main に push する。
- 写真を追加するときは WebP に変換し、EXIF（位置情報など）を消してから `assets/images/gallery/` に入れる。
- ひとことコメントは、眠り姫らしい少しツンデレな口調（「♡」「…」多め）。

## 公開
- GitHub Pages（main ブランチの / から配信）：https://nemurihime9642.github.io/nemurihimegamelp/
- main に push すると数分で反映される。リポジトリは公開設定。

## 構成
- `index.html`：トップ（ヒーロー / Profile / Favorite Games / リンクカード / Schedule / Movie & Clips / Daily Gallery の入口 / フッターSNS）
- `gallery.html`：写真一覧。写真を押すと `<dialog>` で拡大表示。
- `css/style.css`：色は先頭の `:root` 変数で管理。
- `assets/images/`：デザイン画像から切り抜いた仮のイラスト。文字なしの元絵があれば差し替える。

## 未決定
- GAME SUPPORT のリンク先（今は Instagram）
- ゲームカードの画像（今はゲーム名のネオン文字。公式画像ではなく本人のスクショを使う）
- LINE は使わない（ボタン削除済み）
