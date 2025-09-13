# AzureStaticWebApps-knowledge

- まえがき  
BookStationをオンプレミス環境で動かすのではなく、クラウド（Azure）を用いてサーバレス環境で動かしてみる実験です。  
最終的には完成版をいつでもどこでも閲覧できるようになったらいろいろ楽だろうなあという目論見。

## 成果物
今回環境構築するために作成・編集したファイルは以下の通りです。（一部抜粋）

[tree作成用サイト](https://tree.nathanfriend.io/)
```
AzureStaticWebApps-BookStation/
├── .github/
│   └── workflows/
│       └── azure-static-web-apps-ambitious-sky-0a7a51f00.yml
├── api/
│   └── src/
│       ├── functions/
│       │   └── dataaccess.js
│       └── index.js
├── public/
│   ├── favicon.ico
│   └── index.html
└── src/
    ├── assets/
    │   └── logo.png
    ├── App.vue
    └── main.js
```

また、Azure上に作成したリソースは以下の通りです。  
CosmosDBなど使ってみたい気持ちもありましたが、とにかくコスト削減のためストレージアカウントを使用しています。。

|Azure Resource|用途|
|--|--|
|Static Web Apps|静的サイト|
|Logic Apps|API（バックエンド処理）|
|API Connections|データアクセス|
|Storage Account(table)|データソース|

![構成図](img/image01.svg)

## 静的サイトの作成
### Static Web Appsの作成
まずはGithubと連携してWebサイトを作成します。  
作成にあたって参考にしたドキュメントは以下に記載しています。  
[クイック スタート: Azure Static Web Apps を使用して静的サイトを初めて構築する](https://learn.microsoft.com/ja-jp/azure/static-web-apps/getting-started?tabs=vue)

静的アプリを作成するテンプレートが用意されているため、それをもとにリポジトリを作成します。  
[テンプレートリポジトリ(Vue)](https://github.com/staticwebdev/vue-basic)

リポジトリ作成後は、Azureコンソール上でStatic Web Appsを作成します。  
その際に先ほど作成したリポジトリを指定してください。  
![静的サイトの作成01](img/image02.png)

静的Webアプリ作成後、GitHubActionが実行されます。

GitHub Actionとは…ソースコードをビルドしたりnpm installしたりしています。  
webアプリの立ち上げに必要な処理をここで実施してくれる便利な機能です。（CI/CD）
![静的サイトの作成02](img/image03.png)

**※注意**  
このCI/CDの処理は失敗します。（2025/09/12時点）  
原因は、Node.jsでWebサーバを構築する際に参照しているOpenSSLのバージョンに差異があるためです。  
解決策としては、古いOpenSSLのバージョンを参照するようにGitHub Actionsに指示出ししてあげればOKです。  
※CICDの実行内容はymlで定義されているので、以下の部分を追記することで対応可能です。

**AzureStaticWebApps-BookStation/.github/workflows/azure-static-web-apps-ambitious-sky-0a7a51f00.yml**
```yml
- name: Build And Deploy
id: builddeploy
uses: Azure/static-web-apps-deploy@v1
env:                                            # ここを追記
    NODE_OPTIONS: --openssl-legacy-provider     # ここを追記
```


## データソースの作成
### Storage Account(table)の作成
データソースの部分を作成します。  
※オンプレミスと同様の作りにするのであれば、MySQLサーバか、Azureでよく使われるCosmosDB（NoSQL）が一番王道ではありますが、料金の面と学習コストの面から今回はStorage Accountを使用しています。

今回は以下のデータをtableに登録しました。  
PartitionKeyの正しい使い方がいまいちではありますが。。
|PartitionKey|RowKey|Timestamp|content|title|
|--|--|--|--|--|
|information|1|2024-05-03T12:36:43.1970932Z|新しくブックステーションが開設されました。皆さんぜひご利用ください。|BookStation 開設|
|information|2|2025-09-10T08:41:57.5743888Z|新しい書籍が入荷しました。|新書籍入荷|
|information|3|2025-09-10T08:47:36.854053Z|ストレージアカウントからデータを取得|Azureを用いたサーバレスwebアプリ|

![データソースの作成01](img/image04.png)


## API（バックエンド処理）の作成
### Logic Appsの作成
ここまでの手順で作成した静的サイトとデータソースを連携させるための仕組みを作成します。  
具体的には、静的サイトからHTTPリクエストを投げると、Logic Appsのワークフローが実行され、ワークフロー内でデータソースからデータを取得する。といった仕組みになります。

Logic Appsで作成したワークフローは以下の通りです。
![API（バックエンド処理）の作成01](img/image05.png)

この`エンティティの取得（V2）`という箇所でStorage Accountからデータを取得しているのですが、この際にAPI Connectionが必要になります。（他リソースへのアクセス許可のようなもの）

Logic Apps上での最終的な取得結果は以下のようになります。
```json
[
  {
    "odata.etag": "W/\"datetime'2024-05-03T12%3A36%3A43.1970932Z'\"",
    "PartitionKey": "information",
    "RowKey": "1",
    "Timestamp": "2024-05-03T12:36:43.1970932Z",
    "content": "新しくブックステーションが開設されました。皆さんぜひご利用ください。",
    "title": "BookStation 開設"
  },
  {
    "odata.etag": "W/\"datetime'2025-09-10T08%3A41%3A57.5743888Z'\"",
    "PartitionKey": "information",
    "RowKey": "2",
    "Timestamp": "2025-09-10T08:41:57.5743888Z",
    "content": "新しい書籍が入荷しました。",
    "title": "新書籍入荷"
  },
  {
    "odata.etag": "W/\"datetime'2025-09-10T08%3A47%3A36.854053Z'\"",
    "PartitionKey": "information",
    "RowKey": "3",
    "Timestamp": "2025-09-10T08:47:36.854053Z",
    "content": "ストレージアカウントからデータを取得",
    "title": "Azureを用いたサーバレスwebアプリ"
  }
]
```

### APIロジックの作成
Azure上でデータを取得する仕組みは完成したので、静的サイトからこの仕組みを呼び出す処理を記述します。

APIロジックの新規作成はVSCodeの拡張機能から行うと容易に作成できます。
![API（バックエンド処理）の作成02](img/image06.png)

記述するソースコードは以下の通りです。

**AzureStaticWebApps-BookStation/api/src/functions/dataaccess.js**
```javascript
const { app } = require('@azure/functions');

app.http('dataaccess', {
    methods: ['GET', 'POST'],
    authLevel: 'anonymous',
    handler: async (request, context) => {
        context.log(`Http function processed request for url "${request.url}"`);

        // 外部APIのURL
        const externalUrl = 'https://prod-08.japaneast.logic.azure.com:443/workflows/0e78b3fb50784f64b6ad6aab8293efa7/triggers/When_a_HTTP_request_is_received/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2FWhen_a_HTTP_request_is_received%2Frun&sv=1.0&sig=VoXRXosCyaqc8L0KINGSS9d4hLfHVmwpM-q7FVmtP38';

        try {
            const response = await fetch(externalUrl);
            const data = await response.json();

            return {
                status: 200,
                body: JSON.stringify(data),
                headers: { 'Content-Type': 'application/json' }
            };
        } catch (error) {
            return {
                status: 500,
                body: JSON.stringify({ error: error.message }),
                headers: { 'Content-Type': 'application/json' }
            };
        }
    }
});
```

`const externalUrl`の変数に直書きしているURLは先ほど作成したLogic AppsのリクエストURLになります。（この値は環境変数などで隠すべき）


### 取得データ整形・画面表示
取得結果を整形して表示する処理は以下で実装しています。  
**AzureStaticWebApps-BookStation/api/src/functions/dataaccess.js**
```html
<template>
  <div>
    <div>
      <b-table striped responsive hover :items="items" :fields="fields" />
    </div>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      items: [],
      body: "",
      fields: [
        { key: "id", label: "ID" },
        { key: "title", label: "タイトル" },
        { key: "content", label: "内容" },
      ],
    };
  },
  async mounted() {
    const response = await fetch("/api/dataaccess");
    this.body = await response.json();
    for (let item of this.body) {
      this.items.push({
        id: item.RowKey,
        title: item.title,
        content: item.content,
      });
    }
  }
};
</script>
```



ここまで記述ができたら、リポジトリにpushして静的サイトにアクセスしてみます。
![API（バックエンド処理）の作成03](img/image07.png)
きちんとStorage Accountに登録したデータが全権取得できていることが確認できました。

## まとめ
課題は複数ありますが、とりあえずオンプレミスで動作していたWebアプリをクラウドに移行するための方針はある程度固められました。  
今後は、以下のイメージで作成すれば完全に同じWebアプリをAzure上に用意できそうです。
![まとめ01](img/image02.svg)

**補足**  
ここまで実装する際にかかった料金は以下の通りです。
![まとめ02](img/image08.png)
