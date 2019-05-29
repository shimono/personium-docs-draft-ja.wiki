## 予約ロール
以下２つのを予約ロールとして定義し、Cell作成時から（特にロールを登録することなく）これらが使えるようにする。
* _rule
* _engine　

Main Boxと同じようにCell制御オブジェクトとしては扱わない。（消せない・作れない）
ACL(ACLメソッド,Barファイル)で以下のように記述可能とする。


````
  <grant>
    <href>_rule</href>
    <privilege><p:exec /></privilege> 
  </grant>
````

これにより、特にアカウントをつくったりロールを定義することなく、
特定のEngineエンドポイントをRuleで起動可能にしたり、
特定のOData/WebDAV APIをengineから呼べるようにする。


````
  _p.asEngine().cell().
````

## 手を入れるところ
### ACLまわり
* これら予約語を登録可能とする。

### Engine
* asEngine() で以下スペックのトークンをつくるようにする。
** ロール box/_engine  Subject　{CellURL}#_engine

### Rule発火
* Rule 発火時のEngine呼び出し時に発行するトークンの仕様を変える
