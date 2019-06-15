## 現在の問題

### 問題１

現在のESC(Engine Service Collection) におけるserviceSubjectの機構では、subjectには何等かのアカウントを設定する必要がある。
一方でbarファイルでbox配布する際には、インストール先にどのようなアカウントがあるかは事前にわからないため、barファイルでは
serviceSubjectが事実上使えない状態となっている。

またEngineによってアクセスされる前提のDav/ODataリソースのACL設定においては、
多くの場合「Engineでのアクセスの許可」と設定したいニーズがある。
その場合engineロールのようなものをつくってbarファイルに含め、これを使ってのACLのPrincipalを書くことが現在の
主流のプラクティスとなっている。

一方でこのアプリケーションの内部構造上の都合でつくられたロールは他のエンドユーザが意識すべき
ロールと同列で扱われてしまうため、GUI上での表示/非表示の切り替えは普通の方法ではできない。

そのためエンドユーザがわけもわからず、ExtCellにengineロールを紐づけてしまい、セキュリティが
破られてしまうような事態も予見される。

結果として、barファイル配布を前提とするPDSアプリとして以下のようなことが事実上実現できない状態となっている。

- EngineスクリプトのみにRead/Write操作を許すようなDav/ODataリソース設定
- データを一部隠蔽等加工して開示するEngineスクリプト


### 問題２

現在のPersoniumでは、Ruleのマッチによってengineの処理を起動させる場合、
engineのエンドポイントに少しでもアクセス制御がかかっていると、処理の起動がエラーになってしまうため、
本来はルールエンジンにのみ実行を許可するようなアクセス制御をかけたいところ全公開設定にしなくてはならない。

## 解決策

以下２つのを予約済ロールとして定義し、Cell作成時から（特にロールを登録することなく）これらがACL設定(ACLメソッド,Barファイル)上でPrincipalとして使えるようにする。

* __rule
* __engine　

設定例
````
  <grant>
    <href>__rule</href>
    <privilege><p:exec /></privilege> 
  </grant>
````

本機能の実装によってこれらPrincipalにのみ実行を許可するようなアクセス制御を設定することができるようになる。
これらPrincipalはCellが存在する限り存在が約束されているため、Barファイルでのアクセス制御設定として前提条件を
おかずに記述が可能である。

これらMain Boxと同じようにCell制御オブジェクトとしては扱わない。そのため消せないし、作れないし、ExtCellやAccountと紐づけもできない。

### 対応２
Engineのライブラリ上で、以下のような記述が可能となるようにし、この際Engine上で__engineをサブジェクトとし、__engineというロールの設定されたトークンを発行するようにする。
````
  _p.asEngine().cell().
````
### 対応３

Rule エンジンでのEngine呼び出しの際に、__ruleというロールのついたトークンを生成する。

### 別案 ACLのPrincipalとしての記述拡張

現在ACLのPrincipalとしてはRole Instance URLとALLなどのPseudo-principalしか記述可能。
Role以外にCell URLもACL上のPrincipalとしてかけるようにしたらよいのでは？

- ExtCellのURL:  ロールを紐づけなくても、そのCellをSubjectとするユーザならアクセスを許可
- personium-localcell:  自分のCellをSubjectとして持つなら無条件にアクセスを許可
- 自身のBoxのURL:  
- 自身のBoxのAPPCell URL




## 効果

これにより、特にアカウントをつくったりロールを定義することなく、
特定のEngineエンドポイントをRuleで起動可能にしたり、
特定のOData/WebDAV APIをengineから呼べるようになる。




## 手を入れるところ
### ACLまわり
* これら予約語を登録可能とする。

### Engine
* asEngine() で以下スペックのトークンをつくるようにする。
** ロール box/_engine  Subject　{CellURL}#_engine

### Rule発火
* Rule 発火時のEngine呼び出し時に発行するトークンの仕様を変える
