# TeamKUNPluginManager

## 概要
+ TeamKUNPluginManagerのWikiです。

## 特徴
+ TeamKUNPluginManagerは、[PlugMan](https://dev.bukkit.org/projects/plugman), [Installer](https://dev.bukkit.org/projects/plugin-installer)に並ぶ新しいプラグインマネージャです。
+ GitHubと連携し、リポジトリ名だけでプラグインをインストールします。
+ プラグインの依存関係を自動で解決します。
+ クラウド\(GitHub)でプラグインに別名をつけることができます。
+ [apt](https://salsa.debian.org/apt-team/apt)と[npm](https://github.com/npm/cli)を足して2で割ったようなコマンド操作感で、初心者でも簡単に扱うことが可能です。
+ SQLiteを用いて依存関係ツリーを構築します。

## クイックスタート
+ [KPMを初めて使用する](https://github.com/TeamKun/TeamKUNPluginManager/wiki/How-to-Start)
+ [エイリアスを作成する](https://github.com/TeamKun/TeamKUNPluginManager/wiki/Aliases)
+ [組織名を省略する](https://github.com/TeamKun/TeamKUNPluginManager/wiki/Omit-Organization)
+ [KPMをアップデートする](https://github.com/TeamKun/TeamKUNPluginManager/wiki/Update-KPM)
+ [コマンド一覧](https://github.com/TeamKun/TeamKUNPluginManager/wiki/Commands)
+ [インストールのクエリ](https://github.com/TeamKun/TeamKUNPluginManager/wiki/Install-query)

## 姉妹プロジェクト

+ [KPM Updater](https://github.com/TeamKun/KPMUpdater)   
KPMを自動でアップデートします。`/kpm i u`コマンドを用いてアップデートを行ってください。

+ [Plugin Manager Repository](https://github.com/TeamKun/PluginManagerRepository)  
KPMのビルトインのエイリアスを定義します。TeamKunメンバであれば自由に追加することが可能です。

+ [KPM Authorization Server](https://github.com/TeamKun/KPMAuthorizeServer)\[Deprecated・非推奨\]   
KPMの認証を簡単に行うサーバです。現在は使用されていません。

## 謝辞

当プラグインは、以下のオープンソース、API、サービスを使用しています。

+ [Apache Commons/Commons IO](https://commons.apache.org/proper/commons-io/)
+ [brettwooldridge/HikariCP](https://github.com/brettwooldridge/HikariCP)
+ [G00fY2/version-compare](https://github.com/G00fY2/version-compare)
+ [P2P-Develop/PeyangSuperLibrary](https://github.com/P2P-Develop/PeyangSuperLibrary)
+ [r-clancy/PlugMan](https://github.com/r-clancy/PlugMan)

## \[WIP] KPM v3

+ KPMのロジックを書き直したものを, KPMv3として公開することになりました。
+ 詳細は[こちら](v3-KPMv3)。


---

+ [file.io](https://file.io/)
+ [JitPack](https://jitpack.io/)
