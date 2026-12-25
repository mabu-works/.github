# mabu-works

[English](README.md) | [日本語](README.ja.md)

まぶが個人開発する **Web サービス** の組織です。
すべてのサービスは Vercel で公開していて、ブラウザだけで動きます（登録不要・無料）。

- 🌐 個人サイト（全サービスまとめ）: [mabu.vercel.app](https://mabu.vercel.app)
- 💬 まぶ鯖公式サイト: [mabusaba.vercel.app](https://mabusaba.vercel.app)
- 👤 開発者: [@i-mabu](https://github.com/i-mabu)
- 🤖 Bot の組織: [@mabu-bots](https://github.com/mabu-bots)

## サービス一覧

### 防災・生活

| サービス                                | 内容                                                |
| --------------------------------------- | --------------------------------------------------- |
| [bosai](https://bosai.vercel.app)       | 地震・津波・天気の防災情報サイト（ATLAS 連携）      |
| [densha](https://densha.vercel.app)     | 電車・新幹線の運行情報サイト（全国 8 地域と新幹線） |
| [sabasute](https://sabasute.vercel.app) | まぶ鯖 Bot 群の稼働状況を公開するページ             |

### 画像メーカー・加工

| サービス                                | 内容                                                     |
| --------------------------------------- | -------------------------------------------------------- |
| [miaq](https://miaq.vercel.app)         | Make It a Quote Web メーカー（引用画像ジェネレータ）     |
| [nisetsui](https://nisetsui.vercel.app) | Fake Tweet Web メーカー（X 風の投稿カード画像）          |
| [mozaya](https://mozaya.vercel.app)     | 画像にモザイク・ぼかしをかけるツール                     |
| [dokukaki](https://dokukaki.vercel.app) | PDF や画像の上にペンや文字で書き込めるツール             |
| [iropare](https://iropare.vercel.app)   | 画像から色を抽出したり配色を作ったりできるカラーパレット |

### ツール・学習

| サービス                                | 内容                                                   |
| --------------------------------------- | ------------------------------------------------------ |
| [wadaiya](https://wadaiya.vercel.app)   | 話題ガチャ（雑談の話題 109 件）                        |
| [taipingu](https://taipingu.vercel.app) | 日本語タイピングゲーム（ローマ字入力）                 |
| [nazoya](https://nazoya.vercel.app)     | 謎解き・暗号メーカー（暗号化ツールと問題カード作成）   |
| [shuchuya](https://shuchuya.vercel.app) | 集中タイマー（ポモドーロタイマーと集中時間の記録）     |
| [kakupro](https://kakupro.vercel.app)   | 架空プロフィール生成器（カード画像化対応）             |
| [qruya](https://qruya.vercel.app)       | URL やテキストから QR コードを作って保存できるツール   |
| [pasuya](https://pasuya.vercel.app)     | 推測されにくいパスワードを端末の中だけで生成するツール |
| [sekiya](https://sekiya.vercel.app)     | 座席表に名前をランダムで割り当てる席替えツール         |
| [wakeya](https://wakeya.vercel.app)     | 参加者リストをグループに自動で振り分けるツール         |
| [kujiya](https://kujiya.vercel.app)     | 参加者リストから複数人をまとめて抽選できるツール       |
| [rimoya](https://rimoya.vercel.app)     | 画面共有・リモート操作「リモや」                       |

### 遊び・息抜き

| サービス                                  | 内容                                                   |
| ----------------------------------------- | ------------------------------------------------------ |
| [amidaya](https://amidaya.vercel.app)     | あみだくじメーカー（結果画像で共有）                   |
| [ruletto](https://ruletto.vercel.app)     | 汎用ルーレットメーカー（設定 URL 共有対応）            |
| [otoya](https://otoya.vercel.app)         | 環境音ミキサー（雨・波・風・焚き火・電車・夜の虫）     |
| [shindanya](https://shindanya.vercel.app) | 診断メーカー（名前で診断、結果カード画像を共有）       |
| [mikuji](https://mikuji.vercel.app)       | おみくじ（日替わりの運勢と連続訪問の記録）             |
| [chibigame](https://chibigame.vercel.app) | ミニゲーム詰め合わせ（反射神経・色違い当て・数字記憶） |

## 技術メモ

- 静的サイトを中心に、サーバーレス関数（Vercel Functions）を組み合わせた構成
- 全サービス PWA 対応（ホーム画面に追加して使えます）
- リポジトリは原則公開しています
- Web サービス 25 件のソースは [web](https://github.com/mabu-works/web) モノレポの `apps/<名前>` にあります
- 個人サイトは [mabu](https://github.com/mabu-works/mabu)、まぶ鯖公式サイトは [mabusaba](https://github.com/mabu-works/mabusaba) の個別リポジトリです
