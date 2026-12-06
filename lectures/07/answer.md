# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
 # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："EOOQN8SU48M6I"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T01:33:14.578000+00:00 2026/12/06/[$LATEST]01519a859c7e48229a6f6baf59c60b25 Using model: us.amazon.nova-lite-v1:0
2026-12-06T01:33:16.662000+00:00 2026/12/06/[$LATEST]01519a859c7e48229a6f6baf59c60b25 Bedrock response: {"output": {"message": {"content": [{"text": "AWS（Amazon Web Services）は、Amazon.comが提供するクラウドコンピューティングプラットフォームです。AWSは、幅広いクラウドサービスを提供しており、個人や企業がコンピューターリソース、ストレージ、データベース、ネットワーキング、分析、機械学習、IoT、セキュリティなど、さまざまなサービスを利用できるようにしています。\n\nAWSの主な特徴とサービスには以下が含まれます：\n\n1. **コンピューティング**：EC2（Elastic Compute Cloud）など、仮想サーバーを起動・停止できるサービス。\n2. **ストレージ**：S3（Simple Storage Service）などのオブジェクトストレージやEBS（Elastic Block Store）などのブロックストレージサービス。\n3. **データベース**：RDS（Relational Database Service）などのリレーショナルデータベースやDynamoDBなどのNoSQLデータベースサービス。\n4. **ネットワーキング**：VPC（Virtual Private Cloud）やRoute 53などのDNSサービス。\n5. **分析**：RedshiftなどのデータウェアハウスサービスやAthenaなどのクエリサービス。\n6. **機械学習**：SageMakerなどの機械学習サービス。\n7. **開発ツール**：CodeDeployやCodePipelineなどのアプリケーションデプロイメントサービス。\n8. **セキュリティ**：IAM（Identity and Access Management）などのアクセス管理サービスやWAF（Web Application Firewall）などのセキュリティサービス。\n\nAWSは、オンデマンドで利用できる柔軟性と、世界中に広がるデータセンターにより、グローバルな顧客にサービスを提供しています。多くの組織がAWSを利用して、コストを削減し、柔軟性とスケーラビリティを向上させ、ビジネスの成長を加速させています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 373, "totalTokens": 377, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T01:33:16.678000+00:00 2026/12/06/[$LATEST]01519a859c7e48229a6f6baf59c60b25 REPORT RequestId: 654304df-a83d-43d7-b8c9-5ee43b2a2ba7    Duration: 3863.33 ms    Billed Duration: 4207 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 343.25 ms
```

- 気づき・疑問：
```text
シンプルなアプリでも36個という多数のリソースが連携して構築されていることに気づきました。
```

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装
- やったこと：演習内容およびモデルの変更を行い、AIの回答生成時間を比較
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
```text
動作:
- 時刻 2026-12-06T01:33
- モデル us.amazon.nova-lite-v1:0
- トークン数 "inputTokens": 4, "outputTokens": 373
- 実行時間 3863.33 ms
公開範囲: 設定ファイルに事前に記載したメールアドレス利用者のみに公開。ログインしないとチャットボットの機能は利用できない。
構成:
[CloudFront]
aws_cloudfront_distribution.website
aws_cloudfront_origin_access_control.website
data.aws_cloudfront_cache_policy.caching_optimized
data.aws_cloudfront_response_headers_policy.security_headers

[S3]
aws_s3_bucket.website
aws_s3_bucket_cors_configuration.website
aws_s3_bucket_policy.website
aws_s3_bucket_public_access_block.website
aws_s3_object.config_js
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
aws_s3_object.index_html
data.aws_iam_policy_document.website_bucket

[Cognito]
aws_cognito_user.allowed[0]
aws_cognito_user_pool.chatbot
aws_cognito_user_pool_client.chatbot

[API Gateway]
aws_api_gateway_authorizer.cognito
aws_api_gateway_deployment.chatbot
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
aws_api_gateway_integration.chat_post
aws_api_gateway_integration.options["chat"]
aws_api_gateway_integration.options["root"]
aws_api_gateway_integration_response.options["chat"]
aws_api_gateway_integration_response.options["root"]
aws_api_gateway_method.chat_post
aws_api_gateway_method.options["chat"]
aws_api_gateway_method.options["root"]
aws_api_gateway_method_response.options["chat"]
aws_api_gateway_method_response.options["root"]
aws_api_gateway_resource.chat
aws_api_gateway_rest_api.chatbot
aws_api_gateway_stage.prod

[Lambda]
aws_lambda_function.chat
aws_lambda_permission.api_gateway
data.archive_file.chat_lambda
aws_iam_role.chat_lambda
data.aws_iam_policy_document.lambda_assume_role
aws_iam_role_policy_attachment.chat_lambda_basic

[Bedrock]
aws_iam_role_policy.chat_lambda_bedrock
data.aws_iam_policy_document.chat_lambda_bedrock

[other]
aws_cloudwatch_log_group.chat_lambda
data.aws_region.current
data.aws_caller_identity.current


月額試算:　
- 推論の月額は$46.80
- 前提 利用者100人✖️1日30回✖️20日=60000回、入力トークンは平均1000、出力トークンは平均3000と仮定。
      1Mトークンあたりのモデル費用：入力 $0.06 / 出力 $0.24 
```
- AI ツールを使った箇所と、自分で確かめた範囲： 
```text
「演習で作るアプリ」の表の役割とAWSリソースの紐付けをAIツールを使って調査。モデルの内容や費用については自分で確認。
```

- 気づき・疑問：
```text
回答生成の速度について、モデルの性能差だけでなく生成文字数のばらつきやクラウド側の応答揺らぎが大きく影響することが分かりました。
```
### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由： 
```text
terraform.tfvars の model_idをus.amazon.nova-micro-v1:0に変更。アプリによる回答生成速度を早くするため。
```
- plan の差分（最後の行と、変わるリソース）：
```text
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
```
- 変更の前後の結果（同じ質問での違い）：
```text
Using model: us.amazon.nova-micro-v1:0
Bedrock response: {"output": {"message": {"content": [{"text": "AWSは、Amazon Web Services（アマゾン ウェブ サービス）の略で、Amazonが提供するクラウドコンピューティングプラットフォームです。AWSは、世界中の企業や組織がインターネットを通じてアクセスできる幅広いサービスを提供しています。これらのサービスは、データセンターインフラストラクチャを管理する必要がないため、より効率的にITリソースを利用できるようにします。\n\n以下にAWSの主要なサービスの例をいくつか挙げます：\n\n1. **EC2（Elastic Compute Cloud）**: 仮想サーバー（インスタンス）のレンタルサービスです。オンプレミスのサーバーをクラウド上に置き換えることができます。\n\n2. **S3（Simple Storage Service）**: オブジェクトストレージサービスで、大量のデータの長期保存やバックアップに適しています。\n\n3. **RDS（Relational Database Service）**: データベースサービスで、Amazonが管理する関係型データベースをレンタルします。MySQL、PostgreSQL、Oracleなど様々なデータベースエンジンが利用可能です。\n\n4. **Lambda**: サーバーレスコンピューティングサービスで、コードの実行をAWSが自動的にスケールします。イベント駆動型アプリケーションに適しています。\n\n5. **VPC（Virtual Private Cloud）**: 自社のネットワークをAWSのクラウド内に作成できるサービスで、セキュリティとプライバシーを高めるために使用されます。\n\n6. **SNS（Simple Notification Service）**: プッシュ通知やメッセージ配信を行うためのサービスです。\n\n7. **CloudFormation**: アプリケーションやサービスをコードとして定義し、管理するためのサービスです。\n\nAWSは、オンデマンドでの使用、従量課金制、およびパブリッククラウドで利用可能な他の多くのサービスを通じて、幅広い価格設定オプションを提供しています。これにより、企業は必要なリソースに応じて柔軟にスケールすることができます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 408, "totalTokens": 412, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
REPORT RequestId: e14cec2b-7584-4680-b966-4626d8dacf27    Duration: 3965.49 ms    Billed Duration: 4315 ms        Memory Size: 128 MB       Max Memory Used: 90 MB  Init Duration: 349.07 ms
- microモデルは最速のテキスト専用モデルとの説明がAmazonサイトに記載されていたが、3863.33 ms から3965.49 msへと少し遅くなっており、期待した結果とは違った。
```
- 戻し方と、戻した結果：
```text
[戻し方]
terraform.tfvars の model_idをus.amazon.nova-lite-v1:0に変更し、以下コマンドを実行
terraform plan -out=day7.tfplan
terraform apply day7.tfplan

[戻した結果]
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"

Using model: us.amazon.nova-lite-v1:0
Bedrock response: {"output": {"message": {"content": [{"text": "AWS（Amazon Web Services）は、Amazon.comが提供するクラウドコンピューティングプラットフォームです。AWSは、幅広いクラウドサービスを提供し、個人や企業がオンデマンドで、柔軟で拡張性の高いITインフラストラクチャを利用できるようにしています。\n\nAWSの主要なサービスには以下が含まれます：\n\n1. **コンピューティング**：EC2（Elastic Compute Cloud）など、柔軟な仮想サーバーサービス。\n2. **ストレージ**：S3（Simple Storage Service）などのオブジェクトストレージサービス、EBS（Elastic Block Store）などのブロックストレージサービス。\n3. **データベース**：RDS（Relational Database Service）、DynamoDBなどのデータベースサービス。\n4. **ネットワーク**：VPC（Virtual Private Cloud）などの仮想ネットワークサービス。\n5. **セキュリティ**：IAM（Identity and Access Management）などのセキュリティサービス。\n6. **開発ツール**：CodeDeploy、CodePipeline、CodeBuildなどの開発・デプロイメントサービス。\n7. **マネジメントツール**：CloudWatch、CloudTrailなどの監視・管理サービス。\n\nAWSは、企業がコストを削減し、柔軟性と拡張性を持つIT環境を実現するのに役立ちます。また、世界中に広がるデータセンターを活用し、高い可用性と信頼性を提供しています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 298, "totalTokens": 302, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
REPORT RequestId: 252b7a12-e9fa-42e6-a419-27fcb14883bd    Duration: 4426.41 ms    Billed Duration: 4779 ms        Memory Size: 128 MB       Max Memory Used: 90 MB  Init Duration: 352.34 ms

実行時間 
 - 最初のlite 3863.33 ms 
 - micro 3965.49 ms
 - 戻した後のlite 4426.41 ms
```

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-xxxxxxxx-us-east-1 を削除しました。
