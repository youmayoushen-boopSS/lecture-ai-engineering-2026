## 演習

- STEP 3 の plan の最後の行：
  Plan: 36 to add, 0 to change, 0 to destroy.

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

- STEP 4 の apply の最後の行：
  Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の `cloudfront_distribution_id`：
  E13QKFBABTDE1C

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
  HTTP/2 401

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T07:00:31.825000+00:00 2026/12/07/[$LATEST]26553d5d837f45fc8e3deb6fda8d6ad8 Using model: us.amazon.nova-lite-v1:0
2026-12-07T07:00:32.811000+00:00 2026/12/07/[$LATEST]26553d5d837f45fc8e3deb6fda8d6ad8 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問があれば気軽に聞いてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 25, "totalTokens": 27, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T07:00:32.825000+00:00 2026/12/07/[$LATEST]26553d5d837f45fc8e3deb6fda8d6ad8 REPORT RequestId: df133f07-0471-4297-840c-1847490078c5    Duration: 2725.53 ms    Billed Duration: 3083 msMemory Size: 128 MB     Max Memory Used: 90 MB     Init Duration: 356.48 ms
```

- 気づき・疑問：
  Terraformのplanで、作成されるリソースと削除・変更の有無を確認してからapplyすることが重要だと分かった。CloudFront、S3、Cognito、API Gateway、Lambda、Bedrockを組み合わせて、認証付きのチャットアプリを公開できた。認証なしのAPIアクセスは401になり、認証後は回答とLambdaログを確認できた。

## 宿題

- どこまで進んだか：基礎
- やったこと：
  初回デプロイ、ログイン、初回パスワードの変更、チャット回答、認証なしAPIの401、Lambdaログを確認した。
- 基礎の記録：
  - 動作：ログイン後に質問を送り、Bedrockから回答が返った。
  - 公開範囲：`allowed_emails`に設定した利用者のみログインできる認証付きアプリ。
  - 構成：CloudFront、S3、Cognito、API Gateway、Lambda、Amazon Bedrock、CloudWatch Logs。
 - 月額試算：
  1日10回、1か月30日利用すると仮定する。
  1か月の呼び出し回数は300回。
  Bedrockは1回あたり入力2トークン、出力25トークン、合計27トークンだった。
  実際の料金は公式単価を使って計算する。CloudFront、Lambda、API Gateway、Cognito、S3、CloudWatch Logsの料金も利用量に応じて確認する。
- AI ツールを使った箇所と、自分で確かめた範囲：
  AIツールを手順確認とエラーの切り分けに使用した。AWSログイン、Bedrockの応答、terraform plan、terraform apply、公開画面へのログイン、チャット回答、認証なしAPIの401、Lambdaログは自分で確認した。
- 気づき・疑問：
  アプリを公開するには、モデルだけでなく、認証、API、実行環境、ログ、公開範囲を設定する必要があると分かった。

### 実装 の記録

<!-- 未実施 -->

### 発展1 の記録

<!-- 未実施 -->

### 発展2 の記録

<!-- 未実施 -->

## 片付け

## 片付け

- 片付けの状況：済
- `terraform destroy` の最後の行：
  Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除：
  削除完了