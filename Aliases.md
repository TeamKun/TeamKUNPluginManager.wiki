# エイリアス

## 概要
+ エイリアスは、プラグインに別名をつけることができる機能です。
+ 別名はURLである必要なく、`Teamkun/StealPlugin@v1.2`等も使用可能です。
+ サーバレスのエイリアスは現在開発中です。

## 前提

+ エイリアスをアップロードできるHTTP(S)サーバまたは、GitHubアカウント
+ KPM >= alpha-0.1a

## 作成方法
+ 1. エイリアスを定義するJSONを記述します。    
     Scheme: `"エイリアス名": "ダウンロードURLまたはクエリ"`  
     ```json
     {
         "steal": "https://github.com/TeamKun/StealPlugin",
         "a": "https://example.com/ExamplePlugin-1.0.jar"
     }
     ```
+ 2. サーバまたはリポジトリにアップロードします。
+ 3. KPMのconfig.ymlを編集します。
     ```yml
     #19行目
     config:
       - name: エイリアスの一意の名前
         url: エイリアスの直リンク
         auth: false # GitHubのプライベートリポジトリでエイリアスを管理する場合はtrueにセットしてください。
     ```
+ 4. `/kpm update`コマンドを実行します。  
`S: プラグイン定義ファイルのアップデートに成功しました。`と表示されれば成功です。  
![SS](https://github.com/TeamKun/TeamKUNPluginManager/wiki/images/aliases/img.png)
