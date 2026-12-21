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
- STEP 4 の `cloudfront_distribution_id`：EK0Z74D8N70QC
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-14T03:19:03.325000+00:00 2026/12/14/[$LATEST]006d90d6828044129bec1cba4fd589d9 Using model: us.amazon.nova-lite-v1:0
2026-12-14T03:19:04.472000+00:00 2026/12/14/[$LATEST]006d90d6828044129bec1cba4fd589d9 Bedrock response: {"output": {"message": {"content": [{"text": "Terraformは、AWSやAzureなどのクラウドサービスを使って、データセンターやネットワークを簡単に作る・管理するツールです。プログラミング言語を使って、インフラを自動的に管理できるので、効率的に作業できます。例えば、ボタン一つでサーバーを増やしたり、削除したりすることができます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 19, "outputTokens": 68, "totalTokens": 87, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T03:19:04.485000+00:00 2026/12/14/[$LATEST]006d90d6828044129bec1cba4fd589d9 REPORT RequestId: 0f4ae897-414b-4279-adb2-1112bcb2035f    Duration: 3314.69 ms    Billed Duration: 3763 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 447.75 ms
```

- 気づき・疑問：AIへの質問で「Terraformとは何ですか？中学生にもわかるように100文字以内で説明してください。」と、文字数の条件を加えて質問を送ると、回答文字数は100文字を大きく超えており、145文字でした。なぜ文字数制限が守られなかったのか疑問に思います。

- AI ツールの利用範囲：初回の環境構築とデプロイにはCodexを利用しました。その後、各コマンドの意味や不明点をAIに質問しながら、自分自身でビルド、Terraformの初期化・変更計画の確認・適用、チャットの動作確認、Lambdaのログ取得を行い、結果を記録しました。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎

- やったこと：AWSへのデプロイ、動作確認、構成確認、料金試算

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）

動作：
- 使用モデル us.amazon.nova-lite-v1:0
- 実行日時 2026年12月14日 12時19分04秒（日本時間、ログ記録時刻）
- 入力トークン数 19
- 出力トークン数 68
- 合計トークン数 87
- Lambda実行時間 3314.69ms

公開範囲：ログイン画面はURLを知っている人なら閲覧できるが、ログインできるのは事前登録した自分1人のみ。未認証でAPIにアクセスするとHTTP/2 401が返される。また、利用者が自分で新規登録することはできない。

構成：
- CloudFront : 画面の配信（aws_cloudfront_distribution.website）
- S3 : 画面ファイルの保存（aws_s3_bucket.website）
- Cognito : 利用者の認証（aws_cognito_user_pool.chatbot）
- API Gateway : 質問の受付（aws_api_gateway_rest_api.chatbot）
- Lambda : アプリの処理（aws_lambda_function.chat）
- Bedrock : AIによる回答の生成（Amazon Nova Lite）
- CloudWatch Logs : ログの保存（aws_cloudwatch_log_group.chat_lambda）

月額試算：
- 利用者数100人
- 1人あたりの質問数1日10回
- 月間利用日数20日
- 入力単価100万トークンあたり0.06ドル
- 出力単価100万トークンあたり0.24ドル
- 入力料金 = 100人 × 10回 × 20日 × 19トークン × 0.06ドル ÷ 1,000,000トークン = 0.0228ドル
- 出力料金 = 100人 × 10回 × 20日 × 68トークン × 0.24ドル ÷ 1,000,000トークン = 0.3264ドル
- 月額推論料金 = 0.0228ドル + 0.3264ドル = 0.3492ドル

- AI ツールを使った箇所と、自分で確かめた範囲：動作・公開範囲・構成・月額試算を自分で確かめました。ただし、不明な点はAIに尋ねて補助的に使用しました。

- 気づき・疑問：100人が1日10回、月20日間質問したとしても、今回のトークン数であれば月額費用は1ドルにも満たないことがわかり、非常に安価であることがわかって驚きました。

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
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-*-us-east-1 を削除しました。
