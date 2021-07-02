# KPMからGitHub OAuth tokenを生成する。

## 概要
+ KPMを利用するために、KPMからGitHub OAuth tokenを生成するためのガイドです。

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