# koresuki-botの使い方

TSGメンバーはだれでもkoresuki-botを利用して自動で「これすき」を投稿することができます。

1. ランダムなキーを適当に生成する
2. [keys.js](https://github.com/tsg-ut/koresuki-proxy/blob/master/keys.js) を編集して自分のキーのSHA256を追加する
3. masterにpushすると自動でHerokuにデプロイされます
4. デプロイされたらこんな感じでkoresuki-botから「これすき」することができます

    `curl -X POST -H 'Content-Type: application/json' --data '{"key":"********","url":"https://google.com"}' https://koresuki-proxy.herokuapp.com/`

5. あとはIFTTTなどを利用すると各種SNSのブックマークを自動でkoresuki-botに流すことができるようになります

## IFTTTの設定例

### SoundCloud

![](https://i.imgur.com/b18hVcS.png)

### YouTube

![](https://i.imgur.com/LW0Ohe6.png)

### ニコニコ動画

![](https://i.imgur.com/uGYOu2l.png)

### はてなブックマーク

![](https://i.imgur.com/PCQ1lhy.png)