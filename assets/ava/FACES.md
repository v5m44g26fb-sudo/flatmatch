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
- ユナ：`assets/sns/sns-yuna-story.webp`（楽屋の鏡越しショット、イヤモニを整える横顔、ステージ衣装）※正面セルフィーから差し替え済み（ミオのストーリーと型が被っていたため）
- ミオ：`assets/sns/sns-mio-story.webp`（楽屋セルフィー、ピンクのカーディガン）
- DALMÉ公式ストーリー用ワイドショット：`assets/sns/sns-dalme-story.webp`（音楽番組ステージ全景、個人の顔は判別できない距離）

生成時の共通指定： "Photorealistic square headshot portrait ... plain light-gray studio background,
soft even lighting, close-up framing from shoulders up, flawless skin with no moles or beauty marks"

## 本編ペア画像（v66追加：ツーショ／ペアチャレンジ）

なお本人の生成画像許可範囲は従来どおり（作中SNSの「自分」アイコン＋本人のプロフィール写真＋下記のペア画像は
本人の提案・採用による追加）。全て本人の参照写真と各人の既存写真（assets/<person>-1.webp／sns-<person>-selfie.webp）を
同一性参照にして生成し、顔の特徴・ホクロなし（サクヤの小さな頬ホクロ／ユウシの両頬／シオンの左頬・顎の小さなものは
参照由来のみ）を照合済み。シオンは黒髪が固定（金髪化した生成物は不採用）。

- ツーショ（Photos内「ツーショット」アルバム、その人の ep60done で解放。公開投稿には置かない＝作中でも秘密の写真）：
  `assets/sns/ts-hiroto.webp`（楽屋セルフィー）／`ts-sion.webp`（カフェ窓側・ラテアート）／`ts-yushi.webp`（猫カフェ）／
  `ts-jaehee.webp`（カラオケ・デュエット）／`ts-riku.webp`（映画館・ポップコーン）／`ts-ryo.webp`（カフェ・マンゴーパフェ）／
  `ts-sakuya.webp`（朝のパン屋前）
- ペアチャレンジ（IG Reels、既存 chal リールの後ろに chal2 として追加。既存リールの index は不変）：
  `assets/sns/chal2-hiroto.webp`（背中合わせ）／`chal2-sion.webp`（向かい合い・指先）／`chal2-yushi.webp`（フリースタイル・照れ笑い）／
  `chal2-jaehee.webp`（ジャンプ）／`chal2-riku.webp`（向かい合ってハート＝最後のポーズ本命ver.）／`chal2-ryo.webp`（マイク持ち掛け合い）／
  `chal2-sakuya.webp`（静かなシンクロ）
