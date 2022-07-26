# クエリについて

+ クエリは、KPMv3 から導入されたシステムで、プラグインの名前解決で使用されます。
+ `/kpm i ExamplePlugin` の `ExamplePlugin` の部分がクエリです。

## 指定例
+ `TeamKun/StealPlugin`  
  StealPluginの最新バージョンをインストールします。
+ `gh>TeamKun/StealPlugin==v1.0`  
  TeamKunからStealPluginのv1.0をインストールします。
+ `u`
  エイリアス一覧から`u`を探し、インストールします。

## クエリの書式(簡易)

+ クエリは以下の要素で構成されます。
  + 0個または1つの接頭辞
  + 1つ以上のクエリボディ
  + 0個または1つのバージョン指定子
+ 接頭辞とクエリボディは、`>` で区切られます。
+ バージョン指定子は、`==` で区切られます。

### 接頭辞

+ クエリは、クエリリゾルバ というシステムで解決されます。
+ 接頭辞を使用することにより、クエリリゾルバを一意に特定することができます。
+ 接頭辞がなくても、クエリリゾルバは自動的に選定されます。

#### デフォルトで使用できる接頭辞の一覧

+ `spigotmc`
  - エイリアス：`spigot`, `spiget`
  - [spigotmc.org](https://spigotmc.org) を使用して、SpigotMCのリソースを取得します。
  - 注：この接頭辞は、URLにのみ有効であり、SpigotMC上にあるプラグインの検索には使用できません。
  - [`spigotmc.org`](https://spigotmc.org) もしくは、 [`www.spigotmc.org`](https://www.spigotmc.org) がホストのURLクエリは自動的にこのクエリに変換されます。
+ `curseforge`
  - エイリアス：`curse`, `curse`, `forge`, `bukkit`
  - [CurseForge](https://curseforge.com) もしくは [dev.bukkit.org](https://dev.bukkit.org) を使用して、CurseForgeのリソースを取得します。
  - 注：[CurseForge](https://curseforge.com) は、[dev.bukkit.org](https://dev.bukkit.org) と同じオリジンであるために、エイリアスには `bukkit` が含まれます。
  - [`curseforge.com`](https://curseforge.com) もしくは、 [`www.curseforge.com`](https://www.curseforge.com) ないしは [`www.dev.bukkit.org`](https://www.dev.bukkit.org) がホストのURLクエリは自動的にこのクエリに変換されます。
+ `local`
  - エイリアス：`alias`
  - エイリアスとして指定されているプラグインの中から、プラグイン名を解決します。
+ `github`
  - エイリアス：`gh`
  - [GitHub](https://github.com) を使用して、GitHub のリソースを取得します。
  - この接頭辞は特殊で、クエリボディには GitHub の URL もしくは `/` で2つに区切られた `組織名/リポジトリ名` を表す文字列、 `リポジトリ名` を受け入れます。
  - リポジトリ名のみで名前解決を行う場合、[KPMの設定](https://github.com/TeamKun/TeamKUNPluginManager/blob/8db92ae75ed660b49c82fc87f18370798f712f04/src/main/resources/config.yml#L2)の `githubName` に指定された組織のみ検索されます。
  - [`github.com`](https://github.com) もしくは、 [`www.github.com`](https://www.github.com) がホストのURLクエリは自動的にこのクエリに変換されます。

### クエリボディ

+ クエリボディは、クエリリゾルバによって解決される実際の文字列です。
+ クエリリゾルバによって受け入れられる文字列は異なります。
  - URLのみを受け入れるリゾルバ：
    + `spigotmc`
    + `curseforge`
  - プラグイン名のみを受け入れるリゾルバ：
    + `local`
  - リポジトリ名、組織名、URLを受け入れるリゾルバ：
    + `github`


