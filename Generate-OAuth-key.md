# KPMからGitHub OAuth tokenを生成する。

## 概要
+ KPMを利用するために、KPMからGitHub OAuth tokenを生成するためのガイドです。

## 目次

+ [概要](#概要)
+ [前提](#前提)
+ [手順](#手順)
+ [トラブルシューティング](#トラブルシューティング)

## 前提

+ GitHub アカウント  
GitHubアカウントを保有していない場合、トークンを生成することが**できません。**

+ KPM >= v2.5

## 手順

+ 1. `/kpm register`コマンドを発行し、`y`を入力します。  
![Press to Y](https://github.com/TeamKun/TeamKunPluginManager/wiki/images/genkey/press-y.png)
+ 2. 表示されたリンクもしくは[こちら](https://github.com/login/device)に、ブラウザからアクセスします。
+ 3. 表示された認証コードを入力し、Continueをクリックします。  
<img src="https://github.com/TeamKun/TeamKunPluginManager/wiki/images/genkey/press-continue.png" height="350" alt="Press continue"></img>
+ 4. アクセスを許可したい組織を選択し、Authorize TeamKunをクリックします。  
<img src="https://github.com/TeamKun/TeamKunPluginManager/wiki/images/genkey/grant.png" height="550" alt="Grant access"></img>
+ 5. `S: トークンを正常に保管しました！`を表示されたら完了です。

## トラブルシューティング
エラーが発生し、正常終了しなかった場合はこちらを参照して対照してください。

#### `E: エラーが発生しました。`と表示される。
GitHubのサーバに接続できませんでした。しばらくしてからもう一度お試しください。
#### `E: E: エラーが発生しました。: Server response with ...`と表示される。  
GitHubのサーバから不正な応答がありました。もう一度お試しください。
#### `E: エラーが発生いたしました。：有効期限が切れています。`と表示される。  
KPMが発行した一時トークンの有効期限が切れ、失効しました。  
もういちど手順を最初から行ってください。
#### `E: エラーが発生いたしました。：キャンセルされました。`と表示される。  
ユーザが認証をキャンセルしました。もう一度お試しください。

---

上記以外のエラーが発生した場合は、[こちら](https://github.com/TeamKun/TeamKUNPluginManager/issues/new?assignees=peyang-Celeron&labels=Type%3A+Question&template=----.md&title=%E3%80%90%E3%81%97%E3%81%A4%E3%82%82%E3%82%93%E3%80%91%3C%E3%81%97%E3%81%A4%E3%82%82%E3%82%93%3E)からレポートを行ってください。