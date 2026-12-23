# 忘年会クイズ大会

スマホで答える4択の早押しクイズ（ログイン不要）。GitHub Pages で公開し、通信は Firebase Realtime Database を使う。

- 司会：スクリーン用PCで開き、司会用PINを入れて「司会をはじめる」
- 参加者：待ち画面のQRコードを読み取り、ニックネームを入れて「参加する」
- 「全部正解にする」にチェックを入れた問題は、どれを選んでも正解になる（時間切れは0点）
- 音楽は司会の画面で流れるオリジナル曲

Firebase の設定値（apiKey など）は公開を前提とした値。書き込みの制限はデータベースのルールで行っている（ルールはこのリポジトリには置いていない）。

## 使っている素材のライセンス
- `dicebear.js`：DiceBear 9.4.3（コードは MIT License。全文はファイルの先頭）。絵柄は Lorelei（Lisa Wischofsky）・Notionists（Zoish）・Open Peeps（Pablo Stanley）・Pixel Art・Thumbs（DiceBear）で、すべて CC0 1.0
- `img/chara_*.png`：自社のキャラクター（住太君・ひらにゃん・かっちゃん・ゆげまる。広告戦略室のチラシ、ZUTTO道場のお知らせ、Drive「キャラクター」フォルダ、インスタの投稿から切り出した）。社内の忘年会用に使う
- 「いつもの」のキャラクター、BGM、効果音はこのアプリのオリジナル
