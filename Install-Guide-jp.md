## CloudBread Projectの インストール ガイド

- 公式プロジェクトリンク : https://github.com/CloudBreadProject/CloudBread
- 公式プロジェクトフェイスブックグループ : https://www.facebook.com/groups/cloudBreadProject/
- 公式 API reference : http://cloudbreadproject.github.io/

この文書では、開発者に 向けた CloudBread プロジェクト、手続きを 紹介してあげます。CloudBread開発者ガイド関連文書は **[CloudBread Projectのガイド](https://github.com/CloudBreadProject/CloudBread/wiki/Home-jp)**を参考にしてください。

この文書では、CloudBreadプロジェクト、手続きを紹介してあげます。次のような順番で進行可能です。

_ _ _

###CloudBreadの 設置準備事項

この文書は CloudBreadの 設置 作業前に 予め 行うべき 作業を 紹介します。
- Microsoft ID 加入後チェック: 加入有無の確認は、https://mail.live.comに接続してメールボックスが見えれば使用可能なアカウントです。
- Microsoft Azure 登録: CloudBreadは Microsoft Azure クラウドサービスのPaaSプラットフォームを利用して開発されました。CloudBreadを配布するためにまず、Azureの登録を遂行して無料登録は、次のリンクで遂行可能です。(Chrome ブラウザでは不可能であり、IEもバージョンによって設置ができないとします。) https://azure.microsoft.com/ko-kr/free/
  - 無料でAzureを使用するため、追加的に、MSDN購読を したり 、Startup-BizSparkの加入者の場合にも無料で使用可能です。
  - 2015年 4月に公開された Visual Studio Dev Essentialsで毎月充電される25$無料クレジットも可能です。
- Github 加入: https://github.com/で 加入 してください。 自分の Repositoryで Forkする 際に 必要します。
- Slack 加入: http://slack.com で加入して基本グループを設定してください。(CloudBread Scheduler サービスのお知らせ用途で基本として使用します。)
- ユニティ 開発者なら、Unity Studio 5.0 以上から 設置: [Unity ダウンロード ページ](http://unity3d.com/jp/get-unity/download?ref=personal)で受けることができます。
- Postman: http://www.getpostman.com/でダウンロード後Mac用、またはWindows Chrome用を設置します。
- Github Desktopの設置: https://desktop.github.com/で自分のOSに合う Github、デスクトップを設置します。
- SQL Server 2014 クライアント: AzureのSQL Database 管理のためのツールです。SQL 2014ダウンロードリンクで32ビットまたは64ビットバージョンに合った 管理ツールをダウンロードします。
"MgmtStudio 32BIT\SQLManagementStudio_x86.exe" または、"64BIT\SQLManagementStudiox64_KOR.exe"を選択して設置します。
 - **ゲームサーバ開発者なら**、全体の機能を自分の 開発環境で使用するために管理ツールだけ設置するだけでなく ExpressAndTools 32BIT\SQLEXPRWT_**x86**_JPN.exe または、 ExpressAndTools 64BIT\SQLEXPRWT_**x64**_JPN.exe を選択して設置します。
 - node.js 設置: https://nodejs.org/en/ サイトで v5.7 以上のStable バージョンをインストールします。(2016年 3月 基準 5.7.1 バージョン)
 - Visual Studioコミュニティ 2015: [Visual Studio 2015 コミュニティダウンロード](https://www.visualstudio.com/ja-JP/products/visual-studio-community-vs.asp)で受けることができ、ページ下段用途に合わせてインストールしてください。(設置に30分ほど所要されます。)
 - Visual Studio 2015アップデート: Visual Studioのアップデートページ(https://www.microsoft.com/en-US/download/details.aspx?id=49989)で、バージョンに合った設置が 可能です。
 - Azure SDK 2.8 for Visual Studio 2015の 設置: [Azure SDK ダウンロード ページ](https://azure.microsoft.com/en-us/downloads/)で VS 2015 バージョン用 ダウンロードを 設置します。


_ _ _

### Cloudでリソース配布
この文書はARMを通じてリソース(SQL server、web app、mobile appなど)の配布を行うための方法を記述します。
配布は
[CloudBread-ARM](https://github.com/CloudBreadProject/CloudBread-ARM)でできます。

CloudBreadを配布の過程デモ映像: **[ARMを通じたサーバ配布](https://youtu.be/TvtXkRAymcg)**

###配布の過程
1.CloudBread-ARM プロジェクトでforkを遂行。

2.[Deploy to Azure]ボタンをクリック。

3.パラメータの入力。
 - postfix App Name: 生成するすべてのリソースの 固有の名前
 - SQL server login ID: SQLログインに必要なID
 - SQL server login password: SQLログインに必要な 暗証番号

**パラメータの入力する時の注意点**

パラメータ|注意事項
---|---|
postfix App Name|16字以内の秒文字と数字
SQL server login ID|'admin'と使われるID使用不可
SQL server login password|8字以上。特殊文字を一つ 以上含む

4.Resource group 生成。また、すでに作っておいたことがあったら使用可能。

5. 配布約款検討同意する。

6. [Create] buttonで配布。

配布してから10分以内にすべてのリソースを使用することができます。 パラメータの入力に注意だけしていただければすべてのリソースが配布に成功することができます。

###ARM配布後、生成されるインスタンス
配布が完了すれば、次のようなMicrosoft Azureインスタンスが生成されます。例えば、"example"という名で配布した場合

役割 |Azure インスタンスタイプ|インスタンスの名前
---|---|---|
---|---|---|
サービス グループ|[リソース グループ(Resource Group)](https://azure.microsoft.com/ja-JP/documentation/articles/resource-group-portal/)|生成した リソースグループ名
CloudBread サーバー|[モバイル・アプリ(Mobile App)](https://azure.microsoft.com/ja-JP/documentation/articles/app-service-mobile-value-prop/)|example-cb-fe-ma-dev
Admin-Web サーバ |[API アプリ(API App)](https://azure.microsoft.com/ja-JP/documentation/articles/app-service-api-apps-why-best-platform/)|example-cb-adminweb-wa-dev
Socket サーバ |[ウェブ アプリ(Web App)](https://azure.microsoft.com/ja-JP/documentation/articles/app-service-web-overview/)|example-cb-socket-wa-dev
ランキング、ソケットサーバ認証、大量のログの中間貯蔵施設|[Azure Redis Cache](https://azure.microsoft.com/ja-JP/services/cache/)|example-cb-redis-dev
ゲーム データ 保存|[Azure SQL サーバ ](https://azure.microsoft.com/ja-JP/documentation/articles/sql-database-technical-overview/)|example-cb-sqlsvr-dev
ゲーム データ 保存 DB|[Azure SQL データベース ](https://azure.microsoft.com/ja-JP/documentation/articles/sql-database-technical-overview/)|example-cb-sqldb-dev
ログ データ 保存|[貯蔵所 勘定(Storage Accounts)](https://azure.microsoft.com/ja-JP/documentation/articles/storage-introduction/)|examplecbstrdev
Pushのお知らせ|[お知らせのハブ name space](https://azure.microsoft.com/ja-JP/documentation/articles/notification-hubs-overview/)|examplecbpushnndev
Pushのお知らせ|[お知らせのハブ(Notification Hub)](https://azure.microsoft.com/ja-JP/documentation/articles/notification-hubs-overview/)|example-cb-push-nh-dev
CloudBread、ソケット、
Admin-Web サービス 計画|[アプリ サービスの 計画(App Service Plan)](https://azure.microsoft.com/ja-JP/documentation/articles/azure-web-sites-web-hosting-plans-in-depth-overview/)| example-cb-xxx-asp-dev
上記のようなインスタンスがAzureに自動生成されます。
_ _ _

###CloudBread コード 配布
この文書では、CloudBreadをAzureに配布する過程を紹介します。

CloudBread Coreサーバ配布の過程デモ映像 : **[Mobile app 連続配布の過程](https://youtu.be/PqFB60g6TCc)**

この過程前に、 すでにARMを通じてCloudBreadのサービスがAzureに成功的にインストールされたという前提のもとに以下の手続きを実行します。

###CloudBread 配布
次の手続きを通じて、さっき生成したサービスに CloudBreadを配布することができます。
CloudBreadは **Azure モバイルアプリ (Mobile App)** サービスを利用します。

1.  まず、https://github.com/CloudBreadProject/CloudBread リンクに 移動し、右上段の*Fork*を遂行して自分のリポジトリにFork遂行 (配布に必須)
2. 左側 上段 *リソース グループ*で 生成した リソース グループを 選択
3. リソースリストで生成した *アプリ サービス*のタイプの携帯アイコンの形の*モバイル アプリ*を選択
4. *掲示 - 連続 配布* 選択
5. 連続 配布で *Github* 選択
6. *権限付与*の項目に自分のgithubのアカウント確認
7. 組織選択の部分に*個人*確認
8. *プロジェクトの選択*に上の1回の過程でForkを遂行した自分のリポジトリのCloudBreadを選択
9. *支店選択*で、最近の ==2.x.x ブランチ==設定を 使用

上の過程を遂行したらすぐ配布が行われ、初めて遂行 する時5番目の過程でGithubログインを要求することができます。
一般的に5分以内に配布が完了されます。

Gitに慣れて自分のリポジトリで Visual Studioで開発を希望する場合はCloudBread wiki – https://github.com/CloudBreadProject/CloudBread/wiki 文書を参考にしてGit命令でローカルcloneして Visual Studioでプロジェクトを開き、web.configを 修正し、直ちに Visual Studioで配布すればいいです。

_ _ _

###CloudBread 接続文字列処理
この文書はCloudBreadで必須的な接続 文字列(Connection String)乙処理する案を紹介します。

CloudBread接続文字列処理過程デモ映像 : **[DBアクセスのための鍵を取得します](https://youtu.be/WACxMpbGWYg)**

###CloudBreadで、接続文字列
接続文字列は ConnectionStringとして普通アプリケーションがデータベースやストレージにアクセスするためのアカウント 情報とサーバーの情報を含む文字列です。

CloudBreadは、データ処理のための基本のデータベースに **Azure SQL Database**, Key/Value
基盤NoSQLゲームログ保存所に**Azure Table Storage**、インメモリー (In-memory)Key/Valueの 基盤NoSQL貯蔵所でリーダーボード(ランキング)、ソケットサーバ認証、大量のログの処理の中間キューの貯蔵庫の用途で **Redis Cache**を利用します。
各サービスの接続文字列をコピーしてアプリケーションで設定してこそ、正常的にCloudBreadサービスが起動 されます。

###それぞれの接続文字列確認
接続文字列があってこそ、CloudBreadアプリケーションがDBや貯蔵所と連動して完全に動作するように設定可能です。併せて、自身の装備でCloudBreadを追加・修正など開発された場合にも必ずこの連結文字列が必要です。

###データ処理のための基本のデータベースでAzure SQL Database接続文字列確認
1.自分のポータルにログインします。 https://portal.azure.com、ログイン後生成したリソースグループを選択
2.SQLデータベースに生成されたAzure SQL Databaseを 選択
3.*設定*画面で *データベース接続文字列表示*の選択
4.右側に出た *ADO.NET*接続文字列全体を自分の notepadなどに保存

Azure SQL Database 接続文字列確認及びコピー 過程が完了しました。

###Key/Valueの基盤NoSQL貯蔵施設サービスのAzure Table Storage接続文字列確認
1. 自分のポータルにログインします。 https://portal.azure.com、ログイン後生成したリソースグループを選択
2. 形式が*貯蔵所のアカウント*で生成されたAzure Table Storageを選択
3. *設定*画面で右ブレードの*アクセスキー*を選択した後、*接続 文字列*全体を自分のnotepadなどに保存

Azure Table Storage接続文字列確認及びコピー 過程が完了しました。

###インメモリー(In-Memory) Key/Valueの基盤 NoSQL 貯蔵施設サービスであるRedis Cache接続文字列確認
1. 自分のポータルにログインします。 https://portal.azure.com、ログイン後生成したリソースグループを選択
2. 形式が *Redis Cache*に生成されたAzure Redis Cacheを選択
3. *設定*画面で *キー -アクセスキー 表示*の選択
4. 右側ブレードの*Primary connection string (StackExchange.Redis)*の連結文字列全体を自分の notepadなどに保存

Redis Cache接続文字列確認及びコピー過程が完了しました。

もうDBのオブジェクトのインストール過程が必要です。

_ _ _

###CloudBread データベースの設置スクリプト実行
この文書は CloudBreadで必須的な*データベースのオブジェクト* を生成する方案を紹介します。

CloudBread データベースの設置スクリプトの遂行過程 デモ映像 : **[DBのオブジェクト生成](https://youtu.be/yj_w4q84lag)**

###CloudBreadでデータベースのオブジェクト
CloudBreadは内部的にデータ処理のため、Azure SQL Databaseを利用します。このAzure SQL Databaseで ビジネスロジックを処理するための様々なオブジェクトを 自動的に生成する過程を実行します。この自動設置の ためにはWindows コマンドプロンプトでbatchファイルを実行し、SQLCMDを通じた設置を実行します。

###それぞれの接続文字列確認
SQLCMDは基本準備事項で知らせた**SQL Server 2014 クライアントツール**に 含まれています。すでに設置したらSQLCMDを追加設置する必要がありません。SQL Server 2014クライアントはデータベースを連結してから情報を見たり開発及びテストに利用される立派なツールであり、必須推奨設置の事項です。もし、**SQL Server 2014 クライアント**を設置しない聞きになった 場合、SQLCMDを設置すればいいです。
SQLCMDダウンロードリンク -
https://www.microsoft.com/en-us/download/details.aspx?id=36433
もし、ODBC設置が必要とする場合にはODBC設置後再び SQLCMD設置を遂行すればいいです。 ODBCドライバーの インストールリンク: https://www.microsoft.com/en-us/download/details.aspx?id=36434

###設置スクリプト実行のためのデータベース接続情報 確認
スクリプトをスヘンハする時前、自分のAzure SQL Databse接続文字列を通じて" サーバ アドレス"、"データベースの 名前"、"SQL ログイン ID"、" SQL ログイン 暗号"が 必要です。すでに持ってきてnotepadにコピーしておいたAzure SQL Database接続文字列は普通 次のような形式です。
```
connectionString="Server=tcp:**サーバアドレス**,1433;Database=**データベースの名前**;User ID=**SQLログインID**;Password=**SQLログイン暗号**;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;"
```
上のコードで ごらんのように、自分の"サーバアドレス"、"データベースの名前"、"SQL ログイン ID"、"SQL ログイン 暗号"を notepadなどにコピーし、以下の手続きを実行します。

###設置スクリプトの遂行
1. CloudBread DBの設置リポジトリに移動します。
https://github.com/CloudBreadProject/CloudBread-DB-Install-Script  
2. 右 上段のForkを遂行して自分のリポジトリにコピーします。
3. 自分のリポジトリでdownloadしたりgitが慣れた場合 cloneしてローカルにコピーします。
4. ウィンドウでコマンドプロンプトを実行します。 ウィンドウキーを押して"cmd"と入力すれば、すぐ見えます。
5. 命令プロンプトで次のコマンドを遂行して、そのフォルダに移動します。
```
cd "CloudBread-DB-Install-Script ダウンロード 後、圧縮を 解除した 経路
```
6. 次のコマンドを遂行してAzure SQL サーバーに接続されるかチェックします。
```
ping-test.bat サーバ アドレス SQLログインID SQLログイン暗号 データベースの 名前
```
サーバを見つけることができなかったり、ファイアウォール制限(Firewall)エラーが発生することができます。これを解決に向けてAzure ポータル - 生成した リソース グループ - SQL Server-の設定画面で、*ファイアウォール設定の表示*を 選択して、一番上の **クライアントIPアドレス追加**を 押します。
pingコマンドの実行するときサーバのversion情報が 見えれば、首脳の連結です。もし、SQLCMDを捜すことが できないと出たら "C:\Program Files\Microsoft SQL Server\Client SDK\ODBC\110\Tools\Binn"
経路に一般的にSQLCMDが存在します。(インストール経路は私と違うことができます) 次のコマンドでpathを 登録して再びping命令を実行します。
```
path "C:\Program Files\Microsoft SQL Server\Client SDK\ODBC\110\Tools\Binn"
```
正常に結果が出たら成功です。

7. 次のコマンドを遂行してCloudBread DBのオブジェクトを自動インストールします。
```
install-with-sample.batサーバアドレスSQLログイン ID SQL ログイン暗号データベースの名前
```
何のエラーメッセージがない場合、正常実行されたことです。

データベースオブジェクトの生成過程が完了しました。

次に、CloudBread設定過程が必要です。


_ _ _
