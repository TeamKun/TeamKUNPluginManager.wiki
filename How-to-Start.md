# KPMを初めて使用する

## 概要

+ KPMを初めて使用する人向けの簡単なガイドです。
+ スクリーンショットを用いて詳しく解説致します。

## 前提

+ GitHub アカウント
GitHubアカウントを保有していない場合、KPMの使用が一部制限されます。

## 手順

#### 1. [こちら](https://github.com/TeamKun/TeamKUNPluginManager/releases/latest)から、最新バージョンをダウンロードします。  
スクロールした先の`TeamKunPluginManager-<バージョン>.jar`をクリックするとダウンロードすることができます。
![Screen shot](https://github.com/TeamKun/TeamKunPluginManager/wiki/images/start/how-to-download.png)
#### 2. jarをサーバ内の`pluins/`内に配置し、サーバを起動します。
#### 3. GitHubのトークンをKPMに保存します。以下を参照してください。  
  + OAuth keyが既にある場合、`/kpm register <OAuth key>`コマンドを使用してください。  
  + Oauth keyを新しく作る場合は[こちら](https://github.com/TeamKun/TeamKUNPluginManager/wiki/Generate-OAuth-key)を参照してください。
#### 4. `/kpm update`コマンドを実行します。
アップデートを行うことにより、[エイリアス](https://github.com/TeamKun/TeamKUNPluginManager/wiki/Aliases)を更新することができます。  
[エイリアス](https://github.com/TeamKun/TeamKUNPluginManager/wiki/Aliases)を更新した場合は必ず`/kpm update`を行ってください。