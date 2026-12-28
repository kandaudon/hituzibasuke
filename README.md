# ひつじバスケ / Hitsuji Basket

年賀状代わりのブラウザゲームです。まるっこいひつじ10匹を捕まえて、バスケットゴールに入れてください。
A New Year card browser game. Catch ten round sheep and shoot them into the basketball hoop.

## 遊び方 / How to play

- 画面タップ、またはスペースキーだけで遊べます。
  Play with screen taps or the Space key alone.
- 追いかけ中はタップで左右反転し、ひつじの後ろから追いつくと捕まえられます。正面からぶつかると飛び越えられます。
  While chasing, tap to reverse direction and catch the sheep from behind. Head-on, it hops over you.
- ドリブル中は短いタップで進む向きを切り替え、長押しでシュートゲージを出して、良い位置で離してください。
  While dribbling, short-tap to change direction; long-press for the shot gauge and release in the centre.
- 3ポイントは3点、2ポイントとダンクは2点です。120秒のカウントダウンで、時間切れはゲームオーバー。残り時間は得点に影響しません。
  Three-pointers score 3; two-pointers and dunks score 2. You have 120 seconds; running out of time is game over, and remaining time does not affect the score.
- ゲージのちょうど真ん中で離すとレインボーシュートになります。3P・2P・ダンクすべてで決めると次のひつじがレインボーひつじになり、入れると得点2倍、レインボーシュートなら3倍です。
  Release at the exact centre of the gauge for a rainbow shot. Make one from 3P, 2P and dunk range and the next sheep becomes a rainbow sheep, worth double points, or triple with a rainbow shot.

## タイトルメッセージ / Title message

画面左上の「URL生成」ボタンから、メッセージ入りのURLを作れます。生成されるURLは、メッセージを符号化した `?m=` 形式です。
Use the URL button at the top left to create a message URL in the encoded `?m=` form.

```text
https://kandaudon.github.io/hituzibasuke/?m=44Gf44KN44GG44GV44KT44G4CuS7iuW5tOOCguODkOOCueOCseOBl-OCiOOBhu-8gQ
```

従来の `?message=` 形式も使えます。`%0A` で改行できます。
The plain `?message=` form also works; use `%0A` for a line break.

## 動作環境 / Requirements

スマートフォンの縦長画面向けです。PCのブラウザでも遊べます。HIGH SCOREはブラウザ内に保存されます。
Designed for portrait phones; also playable in a desktop browser. The high score is stored in your browser.

## ライセンス / License

MIT License. Copyright (c) 2027 kandaudon <kandaudon@gmail.com>. See [LICENSE](LICENSE).
