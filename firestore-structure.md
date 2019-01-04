# このドキュメントについて

行灯職人への道の firestore の構造を定義するページ

WIP. コードが書きにくければ変わる可能性あり

# コレクション一覧

以下、コレクションの一覧。

```
festivals --- classes --- reviews
                       |- images
                       |- videos
                       |- prizes
                       |- tags
                       |- articles
                       `- resources
prizes --- classes
tags --- classes
articles --- 
resources --- 
users --- 
```

- すべてのドキュメントのIDは自動生成されたものとする (特別な意味を持たせない)
- 非正規化あり
  - Cloud Function で整合性を保つ
- 複数の親が考えられるものは、意味的に最も密接なものを親とし、それ以外は参照を持つかコピーする
  - 例: あるクラスの画像はそのクラスと投稿したユーザが親になりうるが、投稿したユーザよりもどのクラスのものかのほうが重要なため、クラスを親にする

## festivals

| field            | type             | description                      | example                          |
| ---------------- | ---------------- | -------------------------------- | -------------------------------- |
| times            | number           | 何回目の北高祭か                    | 60                               |
| theme            | string           | テーマ                            | 瞬                               |
| theme_kana       | string           | テーマ (かな)                      | またたき                          |
| theme_roman      | string           | テーマ (ローマ字)                  | matataki                         |
| thumbnail_url    | string           | その回のサムネイルがあるURL          | https://host/path/to/thumb.jpg   |
| classes          | collection       | コレクション (classes)             |                                  |

## classes

| field            | type             | description                      | example                          |
| ---------------- | ---------------- | -------------------------------- | -------------------------------- |
| times            | number           | 何回目の北高祭か                    | 60                               |
| grade            | number           | 学年                              | 3                                |
| class            | number           | 組                               | 9                                |
| title            | string           | 行灯題名                          | 魄焰                              |
| title_kana       | string           | 行灯題名 (かな)                    | はくえん                           |
| description      | string           | 行灯紹介文                         | ...                              |
| score            | number           | 行灯の公式点数 (0-9999.999)        | 857                               |
| header_url       | string           | ヘッダ画像のURL                    | https://...                       |
| thumbnail_url    | string           | サムネイル画像のURL                 | https://...                       |
| prizes           | TODO             | 賞のリスト                         |                                  |
| reviews          | collection       | 講評                              |                                  |
| tags             | TODO             | タグのリスト                       |                                  |
| videos           | collection       | 動画                              |                                  |
| images           | collection       | 画像                              |                                  |
| 

## prizes

| field            | type             | description                      | example                          |
| ---------------- | ---------------- | -------------------------------- | -------------------------------- |
| code             | string           | 賞のコード (a-z+)                  | grand                            |
| label            | string           | 賞の名前                          | 行灯大賞                           |
| index            | number           | 賞の順序 (0..100)                 | 100                              |
| color            | array<number>    | 賞の色 (rgba)                     | [255, 51, 0, 1]                  |
| classes          | collection       | classes のコピー                  |                                  |

## tags

| field            | type             | description                      | example                          |
| ---------------- | ---------------- | -------------------------------- | -------------------------------- |
| label            | string           | タグ名                            | 龍                               |

## users

| field            | type             | description                      | example                          |
| ---------------- | ---------------- | -------------------------------- | -------------------------------- |
| uid              | string           | firebase auth の user id         | abcdef                           |
| login            | string           | ログイン名 (`a-zA-Z0-9-_`)         | kohotsunin                       |
| name             | string           | 名前                              | 甲乙人                            |
| biography        | string           | 自己紹介                          | はじめまして                       |
| times            | number           | 卒業期                            | 60                               |
| class_first      | reference        | 1年次のクラス                      | /festivals(times=58)/classes(grade=1,class=5) |
| class_second     | number           | 2年次のクラス                      | /festivals(times=59)/classes(grade=2,class=7) |
| class_third      | number           | 3年次のクラス                      | /festivals(times=60)/classes(grade=3,class=9) |
| chief_first      | boolean          | 1年次に責任者だったかどうか          | false                            |
| chief_second     | boolean          | 2年次に責任者だったかどうか          | true                             |
| chief_third      | boolean          | 3年次に責任者だったかどうか          | true                             |



