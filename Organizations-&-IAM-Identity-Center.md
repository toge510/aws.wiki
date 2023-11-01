## Organizations

アカウント管理サービス。[AWS Organizations の概要](https://docs.aws.amazon.com/ja_jp/organizations/latest/userguide/orgs_introduction.html)

機能
* AWS アカウント を一元管理
* すべてのメンバーアカウントの一括請求
* アカウントを組織単位 (OU) にグループ化

### アカウント

⚠️ AWS アカウント ≠ ユーザーアカウント。1つのAWSアカウントには複数のユーザーとロールを含めることができる。

⚠️ 1つの管理アカウントと、その他残りのメンバーアカウントがある。管理アカウントはアカウント管理に関する権限（作成、削除、招待など）がある。管理アカウントのルートユーザーでサインインすると、アカウントの追加などが可能であるが、メンバーアカウントのルートユーザーでサインインすると、どんなアカウントがあるのかさえわからない。

* [AWS Organizations の用語と概念](https://docs.aws.amazon.com/ja_jp/organizations/latest/userguide/orgs_getting-started_concepts.html)

⚠️ アカウントを作成すると、ルートユーザーに加えて、**OrganizationAccountAccessRole???** というデフォルト名の IAM ロールが AWS Organizations によって自動的に作成される。

* [組織のメンバーアカウントへのアクセス](https://docs.aws.amazon.com/ja_jp/organizations/latest/userguide/orgs_manage_accounts_access.html#orgs_manage_accounts_access-cross-account-role)

### ポリシー

組織内の AWS アカウントのさまざまな機能を管理できる。

例えば、SCP(Service Control Policy)により、組織のアカウント内で使用できるアクセス許可を一元管理できる。アカウント単位のポリシー管理。デフォルトだと、`FullAWSAccess`がすべてのRoot,OU,アカウントに付与されているよう。

* [AWS Organizations のポリシーの管理](https://docs.aws.amazon.com/ja_jp/organizations/latest/userguide/orgs_manage_policies.html?icmpid=docs_orgs_console)

### サービス

組織内でアクションを実行するようにサポートされている AWS のサービスを設定できる。

* [AWS Organizations で使用できる AWS のサービス](https://docs.aws.amazon.com/ja_jp/organizations/latest/userguide/orgs_integrate_services_list.html?icmpid=docs_orgs_console)

<br>

## IAM Identity Center
