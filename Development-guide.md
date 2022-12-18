# 事前に用意するもの

- NodeCG
  - https://github.com/nodecg/nodecg/releases
- Donation Tracker
  - https://github.com/RTAinJapan/donation-tracker/
- Twitch API
  - https://dev.twitch.tv/
- Twitter API
  - https://developer.twitter.com/
- Spotify API
  - https://developer.spotify.com/
- Google API
  - https://developers.google.com/
- Adobe Fonts (旧Typekit)
  - https://fonts.adobe.com/
- 解説応募のスプレッドシート
  - シート名: 解説応募
  - 必要なカラム名
    - 名前 (ニックネーム)
    - Twitter ID
    - Twitch ID
    - ニコニココミュニティ ID
    - 担当ゲームカテゴリ

# NodeCGの導入
- 以下のようにファイルを配置する
  - nodecg-cliで導入したい場合は[公式ガイド](https://www.nodecg.dev/docs/installing/)を参照

```
nodecg/
  |-bundles
  |  └rtainjapan-layouts/
  |      └このリポジトリのいろいろ
  |-cfg
  |  └nodecg.json
  |  └rtainjapan-layouts.json
  :
  |-index.js
  |-package.json
  :
```

- cfgのjsonの定義内容はそれぞれ以下を参照
  - [nodecg.json]()
  - [rtainjapan-layouts.json](https://github.com/RTAinJapan/rtainjapan-layouts/blob/master/configschema.json)
- nodecg、rtainjapan-layoutsそれぞれで`npm install` を実行

# NodeCG起動
- nodecgのディレクトリで以下を実行

```shell
npm run start
```
- エディタでrtainjapan-layoutsのディレクトリを開いてる場合は、以下のように起動するのもあり

```shell
node ../../index.js
```

不足しているconfigがある場合はこの時点でエラーになったり、warnログが表示される。

# RTA in Japanレイアウトのビルド
- rtainjapan-layoutsのディレクトリで以下を実行。以降は差分を検知して自動ビルドしてくれる。

```shell
npm run dev
```
