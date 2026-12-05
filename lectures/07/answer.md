# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：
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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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


- STEP 4 の apply の最後の行：
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：
E3RF1O8MNKTIGD
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
vscode ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 24h \
  --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
2026-12-05T13:51:26.598000+00:00 2026/12/05/[$LATEST]91881ba19ad84fa88c084b81657675f7 Using model: us.amazon.nova-lite-v1:0
2026-12-05T13:51:31.130000+00:00 2026/12/05/[$LATEST]91881ba19ad84fa88c084b81657675f7 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私は多岐にわたる質問に答えたり、情報を提供したり、様々なトピックについて議論したりするのが得意です。例えば：\n\n1. **情報提供**: 科学、技術、歴史、文化など、さまざまな分野に関する情報をお届けします。\n2. **質問への回答**: 具体的な質問や抽象的な疑問について説明します。\n3. **アドバイス**: 勉強法、キャリア、健康、生活の質などに関するアドバイスを提供します。\n4. **クリエイティブな助言**: ストーリーやアイデアの生成、詩や文章の書き方などについてサポートします。\n5. **学習のお手伝い**: 数学の問題、言語の翻訳、プログラミングの質問など、学習をサポートします。\n\n何か具体的にお手伝いできることはありますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 9, "outputTokens": 194, "totalTokens": 203, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T13:51:31.139000+00:00 2026/12/05/[$LATEST]91881ba19ad84fa88c084b81657675f7 REPORT RequestId: a3fb02df-2bc8-4310-bc4f-7adb1a2faba9      Duration: 6360.66 ms    Billed Duration: 6695 ms  Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 334.31 ms

- 気づき・疑問：
Terraformを使って36個のAWSリソースを作成できた。CloudFront経由でチャットアプリにアクセスし、Cognitoでログインした後、AIから回答を得られた。
ログイン情報を付けずにAPIへアクセスすると401が返り、認証によってAPIが保護されていることを確認できた。
Bedrockの直接呼び出しではThrottlingExceptionが発生したが、デプロイしたアプリでは回答を得ることができた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：
TerraformによるAWSへの初回デプロイを実施した。
CloudFrontの公開URLからログインし、チャットアプリで質問と回答を確認した。
認証なしのAPIアクセスでは401が返ることを確認した。
Lambdaのログから、トークン数と実行時間を確認した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
＜動作＞
2026年12月5日 13:51頃（UTC）
使用モデル：us.amazon.nova-lite-v1:0
実際の呼び出し先：共有Bedrockへ切り替え
入力トークン数：9
出力トークン数：194
合計トークン数：203
Lambda実行時間：6360.66 ms
最大メモリ使用量：92 MB
結果：チャットアプリから質問を送信し、AIから正常に回答が返った。
＜公開範囲＞
画面：CloudFrontのURLはインターネットからアクセス可能。ただし、チャット機能の利用にはCognito認証が必要。
API：API Gatewayのエンドポイントはインターネットからアクセス可能だが、認証情報がない場合はHTTP 401となる。
サインアップ：画面からの自由なユーザー登録はできない。Terraformのallowed_emailsに指定されたユーザーのみがログインできる。
ログイン前にできないこと：認証が必要なチャットAPIの利用。
＜構成＞
画面配信：Amazon CloudFront、aws_cloudfront_distribution.website
画面ファイルの保存：Amazon S3、aws_s3_bucket.website
利用者認証：Amazon Cognito、aws_cognito_user_pool.chatbot、aws_cognito_user.allowed[0]
APIの入口：Amazon API Gateway、aws_api_gateway_rest_api.chatbot
アプリの処理：AWS Lambda、aws_lambda_function.chat
AIによる回答生成：Amazon Bedrock
モデル：us.amazon.nova-lite-v1:0、共有Bedrockへの切り替えを確認
ログ：Amazon CloudWatch Logs、aws_cloudwatch_log_group.chat_lambda
インフラ管理：Terraform、stateは別途作成したS3バケットに保存
＜月額費用の試算＞
使用モデル：Amazon Nova Lite（us.amazon.nova-lite-v1:0）
利用条件：利用者100人、1人1日10回、月20日利用と仮定した。
月間質問数：100人 × 10回 × 20日 = 20,000回
1回あたりのトークン数（実測）：入力9トークン、出力194トークン
月間トークン数：
入力：20,000 × 9 = 180,000トークン
出力：20,000 × 194 = 3,880,000トークン
単価（米国東部、オンデマンド）：
入力：100万トークンあたり0.06ドル
出力：100万トークンあたり0.24ドル
入力料金：180,000 ÷ 1,000,000 × 0.06 = 0.0108ドル
出力料金：3,880,000 ÷ 1,000,000 × 0.24 = 0.9312ドル
推論料金の月額：0.0108 + 0.9312 = 0.942ドル
約0.94ドル/月と試算した。

※その他のAWSサービスの費用については無料利用枠の適用条件を別途確認する必要がある。今回の推論料金には含めていない。

- AI ツールを使った箇所と、自分で確かめた範囲：
演習の操作手順やTerraformの実行結果の確認方法について説明を受けた。
AWS CLI、Terraform、ブラウザでの操作は自分で実施した。
plan、apply、ログイン、チャットの回答、
認証なしのAPIアクセス、Lambdaのログを自分で確認した。

- 気づき・疑問：
Terraformを使うことで、複数のAWSサービスをまとめて構築できることが分かった。
また、planで変更内容を確認してからapplyすることで、意図しないリソースの変更や削除を防げると理解した。
認証の仕組みやログの確認方法についても、実際に操作することで理解が深まった。
AWSリソースは利用していない間も料金が発生する可能性があるため、作業終了後の削除が重要だと分かった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 
- `terraform destroy` の最後の行：
Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
バゲットを削除しました。
