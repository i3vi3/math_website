# 宮谷和尭の研究者ウェブサイト

[math.miyatani.org](https://math.miyatani.org/) のソースコードです．Astro で静的なページを生成します．

## 更新するファイル

| 更新内容 | 編集先 |
| --- | --- |
| 所属・研究分野・連絡先 | [`src/pages/index.astro`](src/pages/index.astro) |
| 学歴・職歴 | [`src/pages/cv.astro`](src/pages/cv.astro) |
| 研究論文 | [`src/content/articles/`](src/content/articles/) |
| 解説記事・書評など | [`src/content/miscellaneous/`](src/content/miscellaneous/) |
| ナビゲーション | [`src/components/Menu.astro`](src/components/Menu.astro) |
| 共通レイアウト・スタイル | [`BaseLayout.astro`](src/layouts/BaseLayout.astro) ・ [`global.css`](src/styles/global.css) |

## 業績を追加する

該当するフォルダで既存の JSON ファイルを複製し，ファイル名と内容を変更します．
業績は **1 件につき 1 ファイル** です．[Publications](src/pages/publications.astro) が種別ごとに `date` の新しい順に並べるので，一覧ページの編集は不要です．

### 研究論文

以下は [Asakura 氏との共著論文](src/content/articles/milnor-k-theory-f-isocrystals-and-syntomic-regulators.json) の例です．

```json
{
  "title": "Milnor K-theory, F-isocrystals and syntomic regulators",
  "date": "2023-05-01",
  "coauthors": ["M. Asakura"],
  "journal": {
    "name": "J. Inst. Math. Jussieu",
    "volume": "23",
    "issue": "no. 3",
    "year": "2024",
    "pages": "1357-1415",
    "doi": "https://doi.org/10.1017/S1474748023000208"
  }
}
```

- `date` は並べ替えに使う日付（`YYYY-MM-DD`），`journal.year` は誌面の刊行年です．この例では一覧に **2024** と表示されます．
- 単著の場合は `coauthors` を省きます．現在の表示では，共著者を複数登録しても最初の 1 名だけが表示されます．
- 巻・年・ページは文字列で入力します．号がない場合は `issue` を省きます．
- `doi` には論文タイトルのリンク先となる URL を `https://doi.org/` から入力します．

### 解説記事・書評など

[解説記事の例](src/content/miscellaneous/sk202607.json) または [書評の例](src/content/miscellaneous/susemi2021.json) を複製します．
掲載誌名・年月・ページは `medium.name` にまとめ，補足があれば `description` に書きます．
日本語の記事は `"lang": "ja"` を指定すると，題名の後に「(in Japanese)」と表示されます．

入力項目の定義は [`src/content/config.ts`](src/content/config.ts)，表示の書式は [`src/components/publication_items/`](src/components/publication_items/) にあります．

## 手元で確認する

Node.js と npm を用意し，リポジトリのルートで実行します．

```sh
npm ci
npm run dev
```

`npm ci` は初回と依存関係の変更時に実行します．通常の更新では `npm run dev` だけで起動できます．
ターミナルに表示された URL を開き，業績を更新した場合は `/publications/` で表示順・書誌情報・リンク先を確認します．

公開前に開発サーバーを `Ctrl+C` で停止し，次のコマンドで生成結果を確認します．

```sh
npm run build
npm run preview
```

`dist/` はビルドで生成されるため，修正は `src/` 以下で行います．
