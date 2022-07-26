# コマンドについて

+ KPMでは `/kpm` コマンドを主コマンドとして、具体的な操作はサブコマンドという形で提供しています。
+ `/kpm` コマンドのエイリアスは以下の通りです。
  + `/pm`
  + `/kunpluginmanager`
  + `kunmgmt`
  + `kunpm`
+ 権限は `kpm.use` です。
+ 使用法：`/kpm <サブコマンド> [引数...]`

## コマンド一覧(昇順)

+ `autoremove`
  + 不要な被依存関係を自動で削除します。
  + 権限：`kpm.autoremove`
+ `clean`
  + 削除されたプラグインの設定ファイル/フォルダを削除します。
  + この操作は元には戻せません。
  + 権限：`kpm.clean`
+ ~~`export <all|プラグイン名> [プラグイン名2]...`~~ - 非推奨 => [将来的に削除](v3-Import-Export-Attention.md)されます。この機能のサポートはされません。
  + プラグインの設定ファイルとダウンロードリンクをエクスポートします。
  + また、エクスポートされたパックは [file.io](https://file.io/) に自動でアップロードされます。
  + 注意：実際のjarファイルは同梱されません。\(DMCA)
  + 注意：一度インポートしたパックはもう一度インポートすることはできません。
  + 権限：`kpm.export`
+ `fix`
  + 依存関係ツリーのエラーを修正します。
  + 注意：このコマンドの使用をKPMが指示したとき以外は使用しないでください。
  + 権限：`kpm.fix`
+ ~~`import`~~ - 非推奨 => [将来的に削除](v3-Import-Export-Attention.md)されます。この機能のサポートはされません。
  + エクスポートされたパックをインポートします。
  + 権限：`kpm.import`
+ `info`
  + プラグインの情報を表示します。
  + 権限：`kpm.info`
+ `install <クエリ>`
  + クエリに該当するプラグインをインストールします。
  + [クエリについて](https://github.com/TeamKun/TeamKUNPluginManager/wiki/Install-query)
  + 権限：`kpm.install`
+ `register [トークン]`
  + GitHubのトークンを登録します。
  + 第一引数を省略した場合、KPM公式のGitHubアプリを使用して登録します。
  + 注意：トークンがなにかわからない場合は、第一引数を省略することを推奨します。
  + 権限：`kpm.register`
+ `reload <プラグイン名>`
  + プラグインの設定ファイルを再読み込みします。
  + 権限：`kpm.reload`
+ `status`
  + **KPMの状態**を表示します。
  + 権限：`kpm.status`
+ `uninstall <プラグイン名>`
  + プラグインをアンインストールします。
  + 権限：`kpm.uninstall`
+ `update`
  + KPMのプラグインリポジトリのアップデートを行います。
  + 権限：`kpm.update`
