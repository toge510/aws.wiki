* https://www.youtube.com/watch?v=86Ys0LnMSnY&ab_channel=TinyTechnicalTutorials

## Terminology

![image](https://github.com/toge510/aws/assets/38236031/465c2b2a-d692-40be-a5fd-3098610fc801)

## What we're building

![image](https://github.com/toge510/aws/assets/38236031/be284a26-ad28-411c-b576-41279874265c)

## Cluster

* task, serviceの論理グループ

![image](https://github.com/toge510/aws/assets/38236031/e8e49a48-c001-4da7-aa68-811a00293893)

![image](https://github.com/toge510/aws/assets/38236031/441a3f81-6534-4b35-b5ce-56aa64f7e042)

## Task definition

![image](https://github.com/toge510/aws/assets/38236031/da461254-77d6-467e-ad7d-53f856c4de73)

https://docs.aws.amazon.com/ja_jp/AmazonECS/latest/developerguide/create-task-definition.html

以下を定義する。コンテナに関する情報を定義できる。複数のコンテナを定義可能。

* コンテナイメージ URI
* ポートマッピング
* 環境変数
* タスクサイズ
* コンテナサイズ
* ボリュームとコンテナマウントポイント

## Service

![image](https://github.com/toge510/aws/assets/38236031/3a3b681d-2ff5-4412-a876-dda5e4cf581f)

* Runs multiple tasks of the same kind
* Scales the number of tasks based on load
* Monitors and replaces failed tasks
* Spreads tasks across availability zones
* Orchestrates rolling updates

![image](https://github.com/toge510/aws/assets/38236031/b7ba1252-0981-4329-9da0-6b7d36a9a789)

![image](https://github.com/toge510/aws/assets/38236031/baa853b1-3866-4317-b345-a1183c4d528e)

![image](https://github.com/toge510/aws/assets/38236031/3809a86a-2370-4566-ab01-c91d87ee86e2)

![image](https://github.com/toge510/aws/assets/38236031/16c5353c-cb06-44e7-9bf0-057b917d3f1a)

![image](https://github.com/toge510/aws/assets/38236031/12f2d99c-529e-4c99-878b-68906ec79e50)

![image](https://github.com/toge510/aws/assets/38236031/1f18e1ce-b000-4650-9594-107b98cc490a)

