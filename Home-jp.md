Last Modified 2016-06-16


## CloudBread Projectのインストールガイド

- 公式 プロジェクトリンク : https://github.com/CloudBreadProject/CloudBread
- 公式 プロジェクトフェイスブックグルー :
https://www.facebook.com/groups/cloudBreadProject/
- 公式 API reference :
http://cloudbreadproject.github.io/

この文書では、開発者に向けたCloudBreadプロジェクト使用手順をご紹介致します。CloudBreadの設置関連文書は
**[CloudBread インストールガイド](https://github.com/CloudBreadProject/CloudBread/wiki/Install-guide-kor)**を参考にしてください。

### オープンソースプロジェクト
CloudBreadは、モバイルゲーム、モバイルアプリを向けたほとんどの機能を提供する無料オープンソース(**MITライセンス**)プロジェクト

**100余りのBusiness Logicを基本提供**
- モバイルゲーム開発者はアプリ開発のみが集中
- CloudBreadが提供する APIをパラメータだけ合わせて呼出
- 開発及びテストのためのPostmanコレクションや例題テストアプリ提供
- RestfulAPIを呼び出す関数を別に作ることが必要ないです

**クラウドを活用した最小~最大規模バックエンドサーバ構築**
- クラウド環境を基本アーキテクチャで開発してクラウドの長所をそのまま使用
- サーバーが拡張されてもモバイルゲームとアプリのコードは変わらない
- 垂直拡張(Scale-up)と受刑拡張(Scale-out)選択は自由
- ゲームの性格に合ったサービスのみ使用可能(リアルタイムの通信機能は 除外、大量のログの処理機能除外など)

**セキュリティ、管理および統計情報提供**
- 認証(Authentication)とデータ暗号化(AES256)を選択的使用可能
- GM管理者道具提供(CloudBread-Admin-Webプロジェクト)
- 基本統計を向けた配置(DAU、HAU、DARPUなど)提供
- 無料技術教育提供(ヘカトンやキャンプ)

_ _ _

### CloudBreadサーバとゲームクライアント通信
CloudBreadはAPIサーバー(Core)とリアルタイム通信を行うための Socketサーバーを選択して使用可能です。CloudBreadとゲームクライアントとの通信は下記のように行われます。 リアルタイムのコミュニケーション部分は後でもっと説明していたします。
- HTTP プロトコル
- Restful API
- JSON 形式

例えば、イベント照会API SelGameEvents HTTP Request構造
```
{
    memberID = "member1"
}
```
**SelGameEventsがリターンする HTTP Response 構造
```
{
    EventID ="eventID1", EventName="クリスタル1", 期間=…
    EventID =“eventID2", EventName="良いアイテム1", 期間=…
    EventID ="eventID13", EventName="ボーナスアイテム", 期間=…
}
```
