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
- STEP 4 の `cloudfront_distribution_id`："EXKNO871GWF76"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T03:42:35.531000+00:00 2026/12/05/[$LATEST]77aba712b0d541c4a2f665ff5b50ccd2 Using model: us.amazon.nova-lite-v1:0
2026-12-05T03:42:39.052000+00:00 2026/12/05/[$LATEST]77aba712b0d541c4a2f665ff5b50ccd2 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問や話したいことがありましたら、ぜひ教えてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 28, "totalTokens": 31, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T03:42:39.054000+00:00 2026/12/05/[$LATEST]77aba712b0d541c4a2f665ff5b50ccd2 REPORT RequestId: 79ef3c2c-b550-4f7a-8628-ace9321f61c2Duration: 5275.38 ms    Billed Duration: 5613 ms        Memory Size: 128 MB   Max Memory Used: 92 MB  Init Duration: 337.02 ms
2026-12-05T03:42:59.094000+00:00 2026/12/05/[$LATEST]77aba712b0d541c4a2f665ff5b50ccd2 Using model: us.amazon.nova-lite-v1:0
2026-12-05T03:42:59.815000+00:00 2026/12/05/[$LATEST]77aba712b0d541c4a2f665ff5b50ccd2 Bedrock response: {"output": {"message": {"content": [{"text": "私はオープンアシスタント（Open-Assistant）という名前のAIアシスタントです。多くの質問に答え、さまざまなトピックについて情報を提供したり、対話を楽しんだりするために作成されました。あなたが知りたいことや相談したいことがあれば、お気軽に質問してくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 40, "outputTokens": 65, "totalTokens": 105, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T03:42:59.817000+00:00 2026/12/05/[$LATEST]77aba712b0d541c4a2f665ff5b50ccd2 REPORT RequestId: f34d9812-3fdd-4b96-98b1-afac250e57b3Duration: 723.83 ms     Billed Duration: 724 ms Memory Size: 128 MB  Max Memory Used: 92 MB
```

- 気づき・疑問：2つの質問を入力して回答を得たところ、１回目よりも２回目のほうが質問・回答の文字数が多かったにもかかわらずaws logではDurationやBilled Durationが１回目のほうが長くなった。文字数以外でどのような要素が実行時間に影響を与えたのかが分からなかった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展1
- やったこと：演習のSTEP5まで実施
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：<br>【動作】時刻→2026-12-05T03:42:35.531000+00:00（日本時間2026年12月5日12時42分35.531000秒）、使ったモデル→us.amazon.nova-lite-v1:0、トークン数→入力3・出力28、実行時間→5275.38 ミリ秒<br>【公開範囲】画面のURLにはURLを知る人であれば誰でもアクセスできるが、ログインせずにAPIに接続しようとすると認証エラー（401）により接続を拒否される。<br>【構成】画面の配信（CDN）→CloudFront、画面ファイルの保存→s3、利用者の認証→Cognito、APIの入口→API Gateway、アプリの処理→Lambda、回答の生成→Bedrock、ログ→CloudWatch Logs<br>【月額試算】利用者7人×1日20回×20日=2800回、1回あたりの入力トークン数22・出力トークン数47、us.amazon.nova-lite-v1:0の単価・入力トークン100万個あたり0.06米ドル/出力トークン100万個あたり0.24米ドル<br>推定される月額=2800×(22×0.06/1M+47×0.24/1M)=0.0035米ドル
- AI ツールを使った箇所と、自分で確かめた範囲：<br>【AIツールを使った箇所】Quriを使ってproblem.mdに記載された各コードの意味や、simplechatの各ファイルに記載されたコードの意味を調べた。answer.mdにCodespacesの出力結果を転記する際に各項目が公開しても差し支えない情報かどうかを確認した。<br>【自分で確かめた範囲】problem.mdの説明に沿ってCodespacesからAWSにログインし、stateを保存するs3バケットの作成、s3にアップロードする画面ファイルのビルド、変更計画を確認・適用し、アプリの公開URLからログインした場合とログインしない場合とで動作の確認を行った。また、Amazon Bedrockの料金ページから単価を確認し、月額利用料金の試算を行った。
- 気づき・疑問：今回の宿題で行った試算は演習で実施したアプリの動作確認による入出力トークン数の平均値を用いたため、試算による月額は実際の利用見込みよりもかなり過小評価されている。実際に月額料金を試算する際には利用目的等を踏まえ入出力トークン数を利用見込み人数を十分に大きめに見積もった上で行う必要があると感じた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：<br>①モデルを変更（terraform.tfvars の model_idをus.amazon.nova-micro-v1:0に変更。）<br>②生成の設定を変更（simplechat/lambda/index.py の maxTokensを512から100に変更。）<br>③初期画面に表示するメッセージを変更（simplechat/frontend/src/App.jsxのChatInterfaceの中のメッセージを変更。）
- plan の差分（最後の行と、変わるリソース）：<br>①
"Plan: 0 to add, 1 to change, 0 to destroy." aws_lambda_function.chatのmodel_idが"us.amazon.nova-lite-v1:0" から"us.amazon.nova-micro-v1:0"に変更。<br>②"Plan: 0 to add, 1 to change, 0 to destroy." aws_lambda_function.chatのsource_code_hashが変更。<br>③"Plan: 1 to add, 2 to change, 1 to destroy." aws_s3_object.frontendが新規作成、aws_s3_object.frontendが削除、aws_s3_object.index_htmlが更新。
- 変更の前後の結果（同じ質問での違い）：<br>①例えば、東京大学の住所を訪ねた場合、変更前のモデル（nova-lite）では主要なキャンパスの住所を全て列挙したが、変更後のモデル（nova-micro）では本郷キャンパスの住所のみを回答した。<br>②変更前と変更後の間で回答の内容そのものは大きく変わらないものの、出力トークン数が100に制限されたことにより回答が途中で終わる形になっていた。<br>③修正したとおり初期画面のメッセージが変更された。質問への回答内容等には変更はなかった。
- 戻し方と、戻した結果：git diffでは変更箇所を確認の上、手動でファイルを元に戻した。戻した後再度、画面のビルド、plan、applyを実施し改めてgit diffを実施し、変更箇所がなくなったことを確認。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API
- API の仕様（認証・リクエストとレスポンスの形）：<br>APIキーによる認証。<br>リクエストの形→送信先URL、ペイロード（JSON:"contents","generationConfig"）、ヘッダー（APIキー、ペイロードの形式（JSON））、HTTPメソッド（POST）<br>レスポンスの形→HTTPステータスコード、レスポンスの内容（JSON："candidates", "content"(parts, role), "finishReason"）
- API キーの渡し方：APIキーを AWS Secrets Manager に保存した上で、"aws_secretsmanager_secret"で設定した名前からシークレット（APIキー）を探し、リクエストのヘッダーに渡す。
- 観測した失敗と、その原因・修正の根拠：<br>①terraform planを実行したところ、lambda.tfファイルに実行ロールにSecrets Managerの内容を追加したときの入力内容に誤り（実行ロールの名前の誤り）がありplanが実行できなかったため、正しい名前に修正。<br>②terraform planを実行したところ、lambda.tfファイルに"aws_secretsmanager_secret"を追加した際に指定したシークレット名に誤りがありplanが実行できなかったため、正しい名前に修正。<br>③apply後、チャットアプリに質問を入力した結果、「Request failed with status code 500」のエラーメッセージが表示された。ログを確認したところ実際のエラー原因はHTTP400Badrequestであり、具体的にはリクエストのJSONペイロードの形式の誤り（Bedrockの"messages"という名前から変更漏れ）であった。index.pyのrequest_payloadをGemini APIに合わせて"messages"から"contents"に修正。
- 動作の結果（Lambda のログなど）：<br>同じ質問（桃太郎の話を3行で教えて）を行ったところ、出力トークン数はBedrockが37でGeminiが73と大幅に増えた。また、Bedrockでは連続した文章で３行程度の回答が返されたが、Geminiにおいては1、2、3と項目分けした回答が返された。<br>
2026-12-06T02:55:47.305000+00:00 2026/12/06/[$LATEST]6060673a6396479d8f0225d77d965e27 Using model: gemini-3.5-flash-lite
2026-12-06T02:55:47.305000+00:00 2026/12/06/[$LATEST]6060673a6396479d8f0225d77d965e27 Calling Gemini API with payload: {"contents": [{"role": "user", "parts": [{"text": "桃太郎の話を3行で教えて"}]}], "generationConfig": {"maxOutputTokens": 512, "temperature": 0.7, "topP": 0.9}}
2026-12-06T02:55:48.717000+00:00 2026/12/06/[$LATEST]6060673a6396479d8f0225d77d965e27 Gemini response: {"candidates": [{"content": {"parts": [{"text": "1. おばあさんが川から拾った桃から生まれた桃太郎が、犬・猿・キジを仲間にする。\n2. 鬼ヶ島へ行き、仲間たちと協力して悪い鬼たちを退散させる。\n3. 宝物を持ち帰り、おじいさんやおばあさんと幸せに暮らした。", "thoughtSignature": "EqMBCqABAVjVB3sYJTnzcFstW0HB/g7WN6z2sv5qcuQNAFbb/rfwnIdm+9v39UySYHzEsjuDPw2nvdanLquG5OYRYV7EqfZHXmBdMrADmG0n/cucDbYVOOfmyw6f/hASBbsSWF2Q2QU91Zw78e4Qv1DqfPt9AvEyjGNjVt/rBdCme67p7vCA7jLle17jFD/BCSlLtbBLKLHMn2DhBMxVzebQEidRbw=="}], "role": "model"}, "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 9, "candidatesTokenCount": 73, "totalTokenCount": 82, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 9}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite", "responseId": "tM4Ua7eRAbKbo_UPsY7eoQs"}
2026-12-06T02:55:48.737000+00:00 2026/12/06/[$LATEST]6060673a6396479d8f0225d77d965e27 END RequestId: ab775035-5de0-47a6-b95a-e356d29109dc
2026-12-06T02:55:48.737000+00:00 2026/12/06/[$LATEST]6060673a6396479d8f0225d77d965e27 REPORT RequestId: ab775035-5de0-47a6-b95a-e356d29109dcDuration: 1432.41 ms    Billed Duration: 1981 ms        Memory Size: 128 MB   Max Memory Used: 92 MB  Init Duration: 548.37 ms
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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
