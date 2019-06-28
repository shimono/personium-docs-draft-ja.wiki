## 問題

Cell制御オブジェクトをはじめとするCellレベルAPIは現状アプリ認証済みトークンでなくても触ることができてしまう。
BoxレベルAPI はrequireSchemaAuthz属性の設定でアプリ認証済みトークンによるアクセスに限定可能
ユーザ認証に基づく制御はできているが、アプリ認証による制御ができない。

### 対象とするCell レベル API

* Boxに紐づかないCell制御オブジェクト操作
* CellレベルACLの操作、PROPPATCH
* boxインスストール
* Box再帰削除

## 解決策

### Step1 

* CellレベルAPIへの操作はROPC によって発行されたトークンのみに限定する。
  * 理由： ROPCでの認証は、特権アプリのみが行うことができる前提。

* ROPCでのトークン発行を限定する。
  * TokenエンドポイントのCORS振舞を絞って、Same Originアクセスのみ許可とする。


### Step2

* BoxにCellレベルAPI許可情報を保存する枠組みの整備
  * 特定の権限を付与されたBoxに対応するアプリは、CellレベルAPIに触れるようにする。
   （STEP1でROPCのみとした措置の緩和） 
  * 方式１：BoxのSchemaURL のExtCellにロールを発行
  * 方式２：BoxのSchemaURLを直接セルレベルACLのPrincipalに記述する。

* ROPCでのトークン発行限定を強化する。
  * 特定のクライアント鍵を求める？（方式要検討）

