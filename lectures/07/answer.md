# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`EE3VK3I0GVYEV`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`（本文は `{"message":"Unauthorized"}`）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-13T22:43:34.843000+00:00 2026/12/13/[$LATEST]907d8b9773d244fbb9b0fc9a88eec524 Using model: us.amazon.nova-lite-v1:0
2026-12-13T22:43:36.059000+00:00 2026/12/13/[$LATEST]907d8b9773d244fbb9b0fc9a88eec524 Bedrock response: {"output": {"message": {"content": [{"text": "昔、日本に桃太郎という少年がいました。彼は無人の島から生まれ、巨大な桃から生まれたと言われています。桃太郎は悪い鬼を退治し、恩人であるお年寄りに感謝の気持ちを表し、共に幸せに暮らしました。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 65, "totalTokens": 76, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T22:43:36.063000+00:00 2026/12/13/[$LATEST]907d8b9773d244fbb9b0fc9a88eec524 REPORT RequestId: 8f98838f-aaae-4414-ba5c-5d6d135d058a	Duration: 3038.92 ms	Billed Duration: 3381 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 341.79 ms
```

- 気づき・疑問：
  - Codespaces ではなく、手元の Mac（Terraform 1.17.2、AWS CLI 2.35.4）で行った。state を S3 に置くので、手順は変わらなかった。
  - 自分のアカウントの Bedrock がそのまま使え、ログに `Switching to the shared Bedrock role` は出なかった（共有の Bedrock には切り替わっていない）。
  - 最初の質問は `Duration` が約 3.0 秒で、ほかに `Init Duration` が約 0.34 秒あった。起動済みの Lambda では約 1.0〜1.2 秒だったので、初回だけ遅い。
  - 回答は「無人の島から生まれ、巨大な桃から生まれた」と、内容が誤っていた。HTTP 200 でエラーもログに出ないので、デプロイの成功と回答の品質は別に確かめる必要がある。
  - Lambda の Bedrock の権限は、操作は 2 つに絞られているが、対象は `Resource = "*"`（すべてのモデル）だった。本番なら、使うモデルと推論プロファイルだけに絞りたい。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装（基礎と実装を終えた。発展1・発展2 は未着手）
- やったこと：
  - 基礎：演習の STEP 5 までを終え、動作・公開範囲・構成・月額試算を記録した。
  - 実装：`model_id` を Nova Lite から Nova Micro に変えて再デプロイし、同じ質問で比べてから、Nova Lite に戻した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：2026-12-13 22:43:34 UTC（日本時間 12-14 07:43）に、画面から「桃太郎の話を3行で教えて」と質問し、回答が返った。モデルは `us.amazon.nova-lite-v1:0`、入力 11・出力 65 トークン、`stopReason` は `end_turn`、`Duration` は 3038.92 ms（ほかに `Init Duration` 341.79 ms）、メモリは 128 MB 中 90 MB。
  - **公開範囲**：
    - 画面：URL を知っていれば、ログインしなくても誰でも開ける（ログインせずに開いて 200）。中身はログイン画面まで。S3 バケットは一般公開を禁止していて、CloudFront から配信する。
    - API：Cognito のトークンが必要。ログインせずに `POST /chat` を呼ぶと、Lambda に届く前に API Gateway が 401 を返す。
    - サインアップ：利用者自身ではできない（`allow_admin_create_user_only = true`）。使えるのは `allowed_emails` に書いた自分の 1 アドレスだけ。
  - **構成**（`terraform state list` で確認）：

    | 役割 | リソース |
    |---|---|
    | 画面の配信 | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website`、`aws_s3_object.index_html`・`frontend[...]`・`config_js` |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_stage.prod` など |
    | アプリの処理 | `aws_lambda_function.chat`、`aws_iam_role.chat_lambda` |
    | 回答の生成 | Bedrock のモデル自体はリソースとして作らない。`aws_iam_role_policy.chat_lambda_bedrock`（権限）と環境変数 `MODEL_ID` で使う |
    | ログ | `aws_cloudwatch_log_group.chat_lambda`（保持 7 日） |

  - **月額試算（推論だけ）**：Nova Lite の単価は、100 万トークンあたり入力 $0.06・出力 $0.24（AWS Price List API、us-east-1、2026-12-14 に確認）。質問数は 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月と仮定。

    | 1 回あたりの前提 | 計算 | 月額 |
    |---|---|---|
    | 実測（入力 11・出力 65。短い質問 1 回だけ） | 20,000 ×（11 × 0.06 ＋ 65 × 0.24）÷ 1,000,000 | 約 $0.33 |
    | 会話の履歴も含む想定（入力 2,000・出力 500。講義資料の例） | 20,000 ×（2,000 × 0.06 ＋ 500 × 0.24）÷ 1,000,000 | $4.80 |

    会話を続けると履歴も毎回入力に入るので、実際の利用では 2 行目に近づくと考えられる。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含めていない。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude Code）が行ったこと：コマンドの実行（state バケットの作成、plan、apply、`curl`、ログの取得、比較の測定）、単価の確認と試算、この `answer.md` の下書き。
  - 自分で行ったこと：AWS へのログイン、AI の plan の報告を読んで apply を承認したこと、公開 URL でのログイン・パスワードの設定・質問、返ってきた回答の確認。
- 気づき・疑問：
  - 環境変数を変えただけなので、apply は約 7 秒で終わった。画面や API はそのままで、戻すのも同じ手順でできた。
  - 設定を変えると Lambda の実行環境が作り直され、変更後・戻した後のどちらも、最初の 1 回は約 3 秒かかった。比べるときは、この 1 回を除く必要がある。
  - 単価が安く速いモデルでも、使えるかどうかは回答の中身を見ないと決められない。第4回の評価のように、質問と基準を決めて測る必要がある。
  - 疑問：今回の方法では、変更した瞬間に全部の利用が新しいモデルに切り替わる。一部だけで試すには、発展2 のエイリアスの重み付けが必要になる。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えた。単価が約 42% 安い（100 万トークンあたり入力 $0.06 → $0.035、出力 $0.24 → $0.14）ので、短い質問への応答なら足りるかを確かめるため。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.` 変わるのは `aws_lambda_function.chat` の環境変数 `MODEL_ID` だけ（ほかに出力の `model_id` も変わる）。

```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
        tags                           = {}
        # (32 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
                # (1 unchanged element hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }
```

- 変更の前後の結果（同じ質問での違い）：「桃太郎の話を3行で教えて」を、`aws lambda invoke` で Lambda に直接 5 回ずつ送って比べた（画面と API Gateway は通していない）。全部 200 で、`stopReason` は `end_turn` だった。

  | | Nova Lite（変更前） | Nova Micro（変更後） |
  |---|---|---|
  | 入力トークン | 11 | 11 |
  | 出力トークン（平均、範囲） | 72.4（65〜86） | 64.2（48〜87） |
  | `Duration` の平均（コールドスタートを除く） | 1,070 ms（5 回） | 729 ms（4 回） |
  | 推論の月額（20,000 回、上の平均で計算） | 約 $0.36 | 約 $0.19 |

  - 速さと料金は Micro がよかった。ただし、回数が少なく、戻した後の Lite は平均 974 ms（4 回）だったので、時間の差は目安にとどまる。
  - 内容は、Micro では 5 回とも「桃から犬・猿・キジが現れた」という趣旨の誤りがあり、1 回は「悪 spirits（鬼）」と英語が混ざった。Lite にも誤りはあった（画面での回答の「無人の島から生まれ」など）が、仲間の動物が桃から出てくる誤りはなかった。
  - 「3行で」の指示には、どちらも改行して 3 行にはしなかった。Lite は 3 文でまとめ、Micro は 1 文だけの回答が多かった。
  - 日本語の知識を答える用途では、Micro の安さより内容の誤りのほうが問題なので、Lite のままにする。
- 戻し方と、戻した結果：`terraform.tfvars` は Git に入っていないので、`model_id` を手で `us.amazon.nova-lite-v1:0` に書き直し、plan と apply をした。
  - plan は `Plan: 0 to add, 1 to change, 0 to destroy.`（`MODEL_ID` が Micro から Lite に戻るだけ）、apply は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`。
  - 同じ質問を 5 回送り、ログの `Using model:` が全部 `us.amazon.nova-lite-v1:0` になった。そのあとの `terraform plan` は `No changes.`。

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

- 片付けの状況：済（2026-12-14）。S3・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs・IAM ロールに残りがないことを、AWS CLI で確認した
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 36 destroyed.`（`terraform plan -destroy -out=...` で対象が 36 個だけと確かめ、その計画を `terraform apply` に渡したので、`Destroy complete!` ではなくこの表示になる）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`delete-state-bucket.sh` は、macOS 標準の bash 3.2 では `--query` の引数が正しく渡らず、削除の前にエラーで止まった。state に管理中のリソースがないことを確かめたうえで、同じ操作（すべての版と削除マーカーの削除、バケットの削除）を AWS CLI で直接行い、バケットが残っていないことを確認した
