# Firebase Realtime Database

* NoSQL クラウドデータベース
* データの保管と同期を行うことができる
* オフラインになっても、利用可能な状態を保つ
* 短時間で実行できる操作だけを許可するように設計されている
* レイテンシが非常に低いため、頻繁な状態同期に最適

## データベースの構造

* JSON オブジェクトとして保存される
* 最大32レベルの深さまでデータをネストできる
* 特定の場所にあるデータをフェッチすると、その全ての子ノードも取得されるのでネストしない方がよい

## 書き込み

* `setValue` を使用してデータを特定の参照に保存できます
* 独自のキーを利用するには `push` で一意なキーが生成する
  * UTF-8 でエンコードした、最大 768 バイト
* `updateChildren` : 他の子ノードを上書きする事なく、特定の複数の子に同時に書き込む

## 読み取り

* `ValueEventListener#onDataChange` : パスのコンテンツ全体に対する変更の読み取りとリッスンを行う
  * アタッチされたときに1回、データが変更されると、その度にトリガーされる
  * アタッチ先の変更の監視に必要な最上位レベルに限定する
* `ValueEventListener#onCancelled`
  * 読み取る権限がクライアントにない場合も呼び出される
* `addListenerForSingleValueEvent` :  1回だけトリガーされる

## 削除

* `removeValue`
* `setValue` or `updateChildren` などで null を指定する

## トランザクション

* `doTransaction` は複数回呼び出される
* null を処理できる必要がある
* トランザクションはアプリの再起動を越えて保持されない

## 変更通知

* `ChildEventListener`
* `ValueEventListener`
  * 単一の操作ですべての子をフェッチする場合に便利

## 並べ替え、フィルタリング

* `Query`
* アプリでクエリを使用する場合は、`.indexOn` ルールを定義してサーバ上でキーにインデックスをつける

## オフライン機能の有効化

* `FirebaseDatabase.getInstance().setPersistenceEnabled(true);`
* 接続状態の検出
  * `/.info/connected`

## セキュリティ

* https://firebase.google.com/docs/database/security
* `.read` と `.write` のルールはカスケード式に適用される
  * ネストが浅いパスにあるルールが優先される
  * 同じ階層のルールが異なり一部が `false` であれば `PERMISSION_DENIED` になる
* `.validate` はカスケード式に適用されない
  * `.write` で書き込みデータのチェックもできるが、子要素のルールが効かないので想定外の動作になるので、`.validate` を利用する

### 認証

* Firebase Realtime Database Security Rules
* デフォルトでは Firebase Authentication が必要
  * 認証済みユーザにのみ、読み取りと書き込みが許可される
* `auth` 変数にユーザー情報が入力される

## 運用・保守

### 課金

* 5$/GB
* 読み取り、書き込みに加え、拒否されたオペレーションについても課金対象
* ネイティブ SDK を利用すると、SSL 暗号化コストが削減される

### ツール

* プロファイラツール：読み取り・書き込みオペレーションの概要
  * 速度
  * 帯域幅：一部の通信は含まれていないので料金の見積もりには利用しないこと
  * インデックス付けされていないクエリ
* Firebase コンソール [使用状況]：同時接続数、保存データ数、送信帯域幅、データベースの負荷
* Stackdriver Monitoring：パフォーマンス指標
  * 使用料金の推定
  * パフォーマンス

### 自動バックアップ

* Blaze プランで適用される
* 毎日バックアップが実行され、30日間分保持される
