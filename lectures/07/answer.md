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
- STEP 4 の `cloudfront_distribution_id`：ECB2O2SCH6J4A
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-02T05:13:13.368000+00:00 2026/12/02/[$LATEST]9061dcf85047425bb826a86d4ada8d42 Using model: us.amazon.nova-lite-v1:0
2026-12-02T05:13:16.445000+00:00 2026/12/02/[$LATEST]9061dcf85047425bb826a86d4ada8d42 Bedrock response: {"output": {"message": {"content": [{"text": "LoRA（Low-Rank Adaptation）は、大規模言語モデルの効率的な微調整（ファインチューニング）を目的とした技術です。この技術は、従来のモデル微調整アプローチに比べて計算資源とメモリ使用量を大幅に削減しながら、モデルの性能を向上させることを可能にします。\n\nLoRAの主な特徴は、モデルの重みを直接更新するのではなく、低ランクの行列分解を用いて重みの更新を近似することで、モデルのパラメータ数を最小限に抑えることです。具体的には、モデルの重み行列を低ランクの行列の積として近似し、この近似行列のみを学習することで、モデルの微調整を行います。\n\n主な利点としては以下のようなものがあります：\n\n1. **計算効率の向上**：低ランク行列を用いる事で、計算コストとメモリ使用量を大幅に削減できます。\n2. **パラメータの効率的な使用**：元のモデルの重みを変更せずに済むため、モデルのサイズを小さく保ちながら性能を向上させることができます。\n3. **柔軟性**：LoRAは異なるタスクやデータセットに対して簡単に適用でき、異なるモデルでも再利用可能です。\n\nLoRAは特に、大規模言語モデルやコンピュータビジョンモデルなどの大きなモデルの微調整に有効で、研究や実用での応用が期待されています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 339, "totalTokens": 345, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T05:13:16.449000+00:00 2026/12/02/[$LATEST]9061dcf85047425bb826a86d4ada8d42 REPORT RequestId: 7e3f6c88-bad2-4f4d-ade7-9a2c1755da48 Duration: 4913.65 ms Billed Duration: 5294 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 379.38 ms
```

- 気づき・疑問：erraformを用いることで複数のAWSリソースを一括して構築・管理できることが分かった。また、AWSのログイン用アドレスとアプリの認証用アドレスは独立しており、設定の変更によって対応できることを確認した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：Terraformを用いてAWS上にチャットアプリを構築し、動作確認、公開範囲の確認、構成の確認および月額費用の試算を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- 動作：「LoRAとは何ですか？」と質問し、Amazon Nova Liteから回答が得られた。入力6トークン、出力339トークンであり、Lambdaの実行時間は4913.65 msであった。
  - 公開範囲：URLを知っていればログイン画面を表示できるが、登録された利用者のみチャットを利用できる。一般利用者によるサインアップはできず、未認証のAPIアクセスは拒否される。
  - 構成：CloudFrontとS3による画面配信、Cognitoによる認証、API GatewayによるAPI受付、Lambdaによる処理、Bedrockによる回答生成、CloudWatch Logsによるログ管理で構成されていた。
  - 月額試算：100人が1日10回、月20日利用すると仮定した。月間20,000回の質問に対し、入力6トークン、出力339トークンとし、100万トークンあたりの単価を入力0.06ドル、出力0.24ドルとして計算した結果、月額推論費用は1.6344ドルとなった。無料利用枠およびその他のAWSサービスの料金は含まない
- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを用いて操作手順の確認、エラーへの対処および月額費用の計算を行った。デプロイ、ログイン、回答生成、実行ログおよびリソース構成は自分で確認した。
- 気づき・疑問：Terraformによって複数のAWSサービスを一括管理できることを理解した。また、入力と出力でトークンの単価が異なり、回答の長さが推論費用に大きく影響することが分かった。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除した。
