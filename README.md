# たのしくかける! 4ねんせいのかんじ

小学4年生の漢字202字のなぞりがきアプリ。1年生版（`kanji-practice-1`）と同じ作りで、1つのHTMLファイルだけで動きます。インターネット不要・インストール不要。ブラウザで `index.html` を開くだけです。

## あそびかた

1. メニューから漢字をえらぶ（⭐がついた漢字はクリアずみ）
2. みどりのまるから、やじるしの方向になぞる
3. なぞるとスタンプがついて、さいごに⭐ゲット！

「たすけて」ボタンで今の画をとばせます。「もういちど」でやりなおし、「つぎへ」で次の漢字へ。

## 1年生版とのちがい

| | 1年生版 | 4年生版 |
|---|---|---|
| 漢字数 | 80字 | **202字** |
| タイトル | たのしくかける!1ねんせいのかんじ | たのしくかける!4ねんせいのかんじ |
| ⭐のほぞん | リロードで消える | **ブラウザにほぞんされる**（localStorage キー `kanji4-stars`） |

それ以外（デザイン・音・なぞり判定・スタンプ）は1年生版とまったく同じです。

## 出典・クレジット

- 漢字リスト：文部科学省「小学校学習指導要領（平成29年告示）」別表 学年別漢字配当表（4年生202字、そのままの順番）
- 書き順データ：[KanjiVG](https://github.com/KanjiVG/kanjivg) (CC BY-SA 3.0) © Ulrich Apel — SVGの画パスをサンプリングして点列化したもの。アプリ内のクレジット表示も1年生版と同じです
- 読み：KANJIDIC2（EDRDG）の読みをもとに、4年生が教科書ではじめて出会う読みを1つずつ選定

## 関連

- ひらがな・カタカナ版: https://gachimoto-code.github.io/kana-nazori/
- 1年生版: https://gachimoto-code.github.io/kanji-practice-1/
- 2年生版: https://gachimoto-code.github.io/kanji-practice-2/
- 3年生版: https://gachimoto-code.github.io/kanji-practice-3/
- 5年生版: https://gachimoto-code.github.io/kanji-practice-5/
- 6年生版: https://gachimoto-code.github.io/kanji-practice-6/
