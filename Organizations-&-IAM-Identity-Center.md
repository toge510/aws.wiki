## Organizations

アカウント管理サービス。詳細→[AWS Organizations の概要](https://docs.aws.amazon.com/ja_jp/organizations/latest/userguide/orgs_introduction.html)。

機能
* AWS アカウント を一元管理
* すべてのメンバーアカウントの一括請求
* アカウントを組織単位 (OU) にグループ化

※ 1つの管理アカウントと、その他残りのメンバーアカウントがある。管理アカウントはアカウント管理に関する権限（作成、削除、招待など）がある。管理アカウントのルートユーザーでサインインすると、アカウントの追加などが可能であるが、メンバーアカウントのルートユーザーでサインインすると、どんなアカウントがあるのかさえわからない。詳細→[AWS Organizations の用語と概念](https://docs.aws.amazon.com/ja_jp/organizations/latest/userguide/orgs_getting-started_concepts.html)。

※ [組織のメンバーアカウントへのアクセス](https://docs.aws.amazon.com/ja_jp/organizations/latest/userguide/orgs_manage_accounts_access.html)



⚠️ AWS アカウント ≠ ユーザーアカウント。1つのAWSアカウントには複数のユーザーとロールを含めることができる。

## IAM Identity Center
