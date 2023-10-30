* Amazon Elastic Compute Cloud (Amazon EC2) 
* 仮想サーバーを提供するサービス
* OSからCPU、メモリ、ストレージなどの構成を選択して、仮想サーバーを起動できる。

### ユーザーデータ

Amazon EC2 でインスタンスを起動するとき、起動後にそのインスタンスに**ユーザーデータ**を渡し、一般的な自動設定タスクを実行したり、スクリプトを実行できる。

2 つのタイプのユーザーデータ

* シェルスクリプト
* cloud-init ディレクティブ

注意メモ

* 最初の起動サイクル中にのみ実行
* スクリプトはルートユーザーとして実行。そのため、スクリプトでは sudoコマンドを使用しない。作成したファイルはすべてルートユーザーの所有になる。
* ユーザーデータスクリプトを処理すると、`/var/lib/cloud/instances/instance-id/` にコピーされ、実行される。
* 出力ログ：`/var/log/cloud-init-output.log`

_References_

* [Run commands on your Linux instance at launch](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)

### 起動テンプレート Launch Templates

* 起動テンプレートを使用すると、後で再利用、共有、起動が可能な保存済みインスタンス設定を作成できる。
* テンプレートには複数のバージョンを含めることができる。

### インスタンス購入オプション

* スポットインスタンス.   
  休止中の EC2 キャパシティーを使用するインスタンスで、オンデマンド価格より低料金で利用