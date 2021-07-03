# 組織名を省略する

## 概要
+ 依存関係解決時に組織名を省略することができるようになります。
+ 組織名を省略可能な組織のみ依存関係の解決が可能です。

## 前提
+ KPM >= alpha-0.1a
+ Authorized KPM
OAuth keyが既にある場合、/kpm register <OAuth key>コマンドを使用してください。  
Oauth keyを新しく作る場合は[こちら](https://github.com/TeamKun/TeamKunPluginManager/wiki/Generate-OAuth-key)を参照してください。

## 手順
+ 1. `config.yml`を編集します。  
   2行目
     ```
     githubName: [TeamKUN, <追加したい名前>]
     ```
+ 2. サーバを再起動します。