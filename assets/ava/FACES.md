# 架空キャストの固定フェイス仕様（v45〜）

ルール：架空の人物は **1人につき1つの顔** を持ち、全箇所（アイコン／フィード／ストーリー／集合写真等）で
同じ顔ファイルを使う。登場のたびに顔が変わるのは禁止。追加でその人物の写真を生成する場合は、
下記の特徴指定をそのまま使い、生成後に必ず基準ファイルと同一人物に見えるか照合すること。
ホクロ等の特徴は足さない（全員「no moles or beauty marks」で生成）。

基準ファイルは `src-<name>.webp`（512px 原画）。アイコン用は `face-<name>.webp`（256px）。

| 人物 | アカウント | 基準ファイル | 特徴（固定指定） |
|---|---|---|---|
| ユナ | yuna_dalme（IG/X） | src-yuna.webp | DALMÉリーダー・メインボーカル、韓国人女性25歳。センター分けの長いダークブラウンストレート、整った眉、穏やかで自信のある眼差し、ナチュラルなアイドルメイク、ピンク系リップ、アイボリーのブラウス |
| セア | sea_dalme（IG） | src-sea.webp | DALMÉメインダンサー、韓国人女性23歳。黒髪のハイポニーテール、シャープな輪郭と顎ライン、強いアイライン、 piercing な眼差し、黒のノースリーブトップ |
| ミオ | mio_dalme（IG） | src-mio.webp | DALMÉ末っ子・サブボーカル、日本人女性20歳。肩までのライトブラウンのボブ（ゆるいウェーブ）、丸く柔らかい輪郭、明るい笑顔、フレッシュなナチュラルメイク、パステルピンクのカーディガン |
| ジュン | jun_kairo（IG） | src-jun.webp | KAIROメンバー、韓国人男性23歳。ミディアムのアッシュブラウン、柔らかいサイドパート、清潔感のある端正な顔立ち、穏やかな笑顔、白シャツ＋ベージュのニットベスト |
| ミカ | choreo_mika（IG） | src-mika.webp | 振付師、日本人女性31歳。黒髪のショートボブ、最小限のナチュラルメイク、自信のある落ち着いた表情、黒のクルーネック、シルバーのフープピアス |
| リン | stylist_rin（IG） | src-rin.webp | スタイリスト、日本人女性28歳。片側に流したダークブラウンのロングウェーブ、きちんとしたメイクと深めのリップ、黒のブレザー、ゴールドの小ぶりピアス |

追加写真（ストーリー用、基準ファイルの顔で生成・照合済み）：
- ユナ：`assets/sns/sns-yuna-story.webp`（本番後の楽屋セルフィー、ステージ衣装）
- ミオ：`assets/sns/sns-mio-story.webp`（楽屋セルフィー、ピンクのカーディガン）
- DALMÉ公式ストーリー用ワイドショット：`assets/sns/sns-dalme-story.webp`（音楽番組ステージ全景、個人の顔は判別できない距離）

生成時の共通指定： "Photorealistic square headshot portrait ... plain light-gray studio background,
soft even lighting, close-up framing from shoulders up, flawless skin with no moles or beauty marks"
