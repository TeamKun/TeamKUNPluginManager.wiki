# 名前解決のクエリ

## ！！この項目は KPMv2 のクエリを説明しています！！
+ KPMv3 のクエリについては[こちら](v3/features/About-Query.md)


## 前提

+ トークンが設定された TeamKUNPluginManager
OAuth keyが既にある場合、/kpm register <OAuth key>コマンドを使用してください。  
Oauth keyを新しく作る場合は[こちら](https://github.com/TeamKun/TeamKunPluginManager/wiki/Generate-OAuth-key)を参照してください。

## 概要
+ インストール時等に指定するクエリについてのガイドです。

## 指定方法

+ `<組織名>/<リポジトリ名>[@<バージョン>]`  
GitHubのリリースからダウンロードします。  
@バージョン を省略した場合、最新バージョンがインストールされます。

+ `<リポジトリ名>`  
KPMの`config.yml`内の`gitHubName`内に記述されてる組織を省略できます。  
詳しくは[こちら](#)を参照してください。

+ `<プロトコル>://<サーバ>[:<ポート>]/[path/to]/<ファイル名>`
HTTPサーバからファイルをダウンロードします。  

+ `https://spigotmc.org/resources/<リソース名>.<ID>[/download?version=<バージョン>]`  
SpigotMCからファイルをダウンロードします。  
バージョンパラメタで、バージョンを指定できます。

+ `https://curseforge.com/minecraft/bukkit-plugins/<リソース名>[/files[/<バージョン>]]`  
Curseforgeからファイルをダウンロードします。  

+ `https://dev.bukkit.com/projects/<リソース名>[/files[/<バージョン>]]`  
Bukkitからファイルをダウンロードします。

## 指定例
+ `TeamKun/StealPlugin`  
StealPluginの最新バージョンをインストールします。
+ `StealPlugin@v1.0`  
StealPluginのv1.0をインストールします。
+ `https://example.com/plugins/ExamplePlugin-1.0.jar`  
example.comからExamplePluginをインストールします。
+ `u`
エイリアス一覧から`u`を探し、インストールします。
