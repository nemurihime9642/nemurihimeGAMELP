# 眠り姫 LP ― 修正ガイド

困ったら、このページを見ればOK！

**公開中のサイト：** https://nemurihime9642.github.io/nemurihimeGAMELP/
（GitHub Pages・無料。直したものは数分で自動的に反映されます）

---

## いちばんかんたん：Claudeに頼む

1. **このURLを開く**（ブックマークしておく）
   https://claude.ai/code/session_01PdBiU35o6snUNz3atvPKbL
2. チャットで、やりたいことをそのまま書く
   - 「この写真を一覧に追加して。ひとことは〇〇」（写真も貼る）
   - 「プロフィールの好きなものに『猫』を足して」
   - 「Fortniteのひとことを〇〇に変えて」

手順を覚えておく必要はありません。

> 上のURLが開けないときは、claude.ai/code で新しいチャットを始めて、
> リポジトリ **nemurihime9642/nemurihimegamelp** を選んでから頼めばOK。

---

## 自分で直したいとき（GitHubのサイトで）

下のリンクを押すと、すぐ編集画面が開きます。
書き換えたら、右上の緑ボタン **「Commit changes」** を押せば保存されます。

| やりたいこと | 開くリンク |
|---|---|
| トップページの文章を直す | https://github.com/nemurihime9642/nemurihimegamelp/edit/main/index.html |
| 写真一覧の文章を直す | https://github.com/nemurihime9642/nemurihimegamelp/edit/main/gallery.html |
| 写真をアップロードする | https://github.com/nemurihime9642/nemurihimegamelp/upload/main/assets/images/gallery |
| 色やデザインを直す | https://github.com/nemurihime9642/nemurihimegamelp/edit/main/css/style.css |

ファイルの中に日本語で「ここを変える」と書いてあります。

### 写真を一覧に足す手順

1. 上の「写真をアップロードする」から写真を入れる（例：`photo04.jpg`）
2. 「写真一覧の文章を直す」を開き、次のかたまりをコピーして、最後の `</li>` の下に貼る

   ```html
           <li class="photo">
             <button type="button"><img src="assets/images/gallery/photo04.jpg" alt="写真の説明"></button>
             <p>ひとこと</p>
           </li>
   ```

3. ファイル名とひとことを書き換えて「Commit changes」

---

## ファイルの場所

| ファイル | 中身 |
|---|---|
| `index.html` | トップページ（プロフィール・ゲーム・SNSリンクなど） |
| `gallery.html` | 写真一覧ページ |
| `css/style.css` | 見た目（色・大きさ・並び方） |
| `assets/images/` | イラスト |
| `assets/images/gallery/` | 日常の写真 |

## SNSのURL

| SNS | URL |
|---|---|
| YouTube | https://www.youtube.com/@Cassis_ry |
| Instagram | https://www.instagram.com/r_ohime/ |
| X | https://x.com/rize96neko |
