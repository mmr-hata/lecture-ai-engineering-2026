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
- STEP 4 の `cloudfront_distribution_id`：E2MWVLC2UYHHE7
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T03:49:21.979000+00:00 2026/12/05/[$LATEST]b557ae92ad674b37bca41d5cb75150a0 Using model: us.amazon.nova-lite-v1:0
2026-12-05T03:49:26.294000+00:00 2026/12/05/[$LATEST]b557ae92ad674b37bca41d5cb75150a0 Bedrock response: {"output": {"message": {"content": [{"text": "Fable5.2という具体的なツールやソフトウェアについての情報は、私の知識範囲内で確認できません。Fableは一般的に、Microsoft Researchが開発した.NET言語向けの高度なコンパイラツールです。FableはF#コードをJavaScriptやTypeScriptに変換するためのツールとして知られています。\n\nもし特定のバージョン（Fable 5.2）に関する情報やその利用方法について知りたい場合は、以下の方法を試してみてください：\n\n1. **公式ドキュメント**: Fableの公式ウェブサイトやGitHubリポジトリをチェックして、最新のドキュメントやリリースノートを探してください。Fableの公式ドキュメントには、新しいバージョンの利用方法や変更点が記載されていることが多いです。\n\n2. **GitHub**: Fableのリポジトリにアクセスして、リリースタグや変更ログを確認することができます。FableのGitHubページは通常、バージョンごとの変更点や利用方法についての情報を提供しています。\n\n3. **コミュニティフォーラム**: Fableのユーザーコミュニティやフォーラム（例えば、Stack OverflowやRedditなど）で質問を投稿してみてください。他の開発者からの回答やアドバイスが得られるかもしれません。\n\n4. **サポートチャネル**: Fableの開発チームやコミュニティ管理者がいる場合、公式サポートチャネルやフォーラムを通じて問い合わせることができます。\n\n具体的な質問や問題があれば、それらも明記していただければ、さらに具体的なアドバイスを提供できるかもしれません。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 15, "outputTokens": 307, "totalTokens": 322, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T03:49:26.301000+00:00 2026/12/05/[$LATEST]b557ae92ad674b37bca41d5cb75150a0 REPORT RequestId: 353e9946-edfa-45cd-986d-625d15e5b874	Duration: 6143.18 ms	Billed Duration: 6502 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 358.05 ms

```

- 気づき・疑問：
Lambda の権限が `Resource = "*"` になっているのを見て、すべての権限を許可しているのか、危なくないのかと感じ、誤解した。AI（Claude）に確認すると、許可される操作は Bedrock のモデル呼び出し 2 つに限られ、`*` は対象のモデルを絞らないという指定だった。使うモデルは環境変数 MODEL_ID で決まり画面からは選べないが、設定やコードを変更すると別のモデルも呼べることを理解した。費用が増える可能性があるので変更せずに提供されたモデルのみの使用とした。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Terraform で配布のチャットアプリを自分の AWS アカウントにデプロイし、ログインと回答、ログインしない場合の 401、Lambda のログを確認した。質問を2問追加してトークン数の増え方を見て、公開範囲・構成・月額試算を記録した。実装・発展1・発展2 は行っていない。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-05 12:49（JST。ログの時刻は UTC の 03:49）に画面から1問送り、回答を確認した。モデルは us.amazon.nova-lite-v1:0、入力15・出力307トークン（合計322）、stopReason は end_turn。Lambda の実行時間は 6,143 ms（課金対象 6,502 ms）、起動時間 358 ms、メモリは 128 MB 中 90 MB。表示したログに Switching の行はなく、自分のアカウントの Bedrock で回答した。同じ会話で2問続けると、入力は 342、671 トークンに増えた（出力は 300、153）。
  - 公開範囲：画面（CloudFront）は、URL を知っていれば誰でもログイン画面まで開ける。ログインできるのは allowed_emails に書いた1件のアドレスだけで、サインアップはできない（cognito.tf の allow_admin_create_user_only = true。画面にも新規登録のタブは無かった）。API の POST は Cognito のトークンが必要で、ログインせずに呼ぶと 401 になった。OPTIONS（ブラウザの事前確認）だけは認証なし。ログインしないと質問は送れない。
  - 構成（terraform state list の resource は36個。ほかに data が8個）：
    - 画面の配信：aws_cloudfront_distribution、aws_cloudfront_origin_access_control
    - 画面ファイルの保存：aws_s3_bucket.website と、その設定・aws_s3_object
    - 認証：aws_cognito_user_pool、aws_cognito_user_pool_client、aws_cognito_user
    - API の入口：aws_api_gateway_*、aws_lambda_permission
    - アプリの処理：aws_lambda_function.chat、aws_iam_role と権限
    - 回答の生成：Amazon Bedrock（リソースは作らず、Lambda の権限と環境変数 MODEL_ID で呼び出す）
    - ログ：aws_cloudwatch_log_group
    - このほかに、state 保存用の S3 バケットをスクリプトで作成した
  - 月額試算（推論のみ、無料利用枠を引く前）：前提は 10人 × 1日10回 × 30日 ＝ 3,000問／月、1会話は3問（＝1,000会話）。実測した3問の会話では、入力の合計 1,028・出力の合計 760 トークン。単価は Amazon Bedrock の料金ページ（2026-12-05 確認、米国東部、Standard、Nova Lite）の入力 USD 0.06・出力 USD 0.24（100万トークンあたり）。入力 1,028,000 トークンで USD 0.062、出力 760,000 トークンで USD 0.182、合計 約 USD 0.24／月。参考として、全部が1問だけの会話（入力15・出力307）なら約 USD 0.22。会話が長くなるほど入力が増える。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs などの料金は含まない。無料利用枠の条件は確認していない。
- AI ツールを使った箇所と、自分で確かめた範囲：AI（Claude）に、手順の案内、コマンドの用意、出力の読み方の説明、記録文の下書き、answer.md の記入位置の修正と記入のスクリプト作成を頼んだ。自分では、コマンドの実行、plan の件数の確認、画面でのログインと質問、料金ページでの Nova Lite の単価の確認、質問数の想定（3,000問／月）を行った。構成の対応づけと「1会話＝3問」の想定は、AI の下書きを使った。
- 気づき・疑問：会話を続けると入力トークンが増えること（15→342→671）、費用の大半は出力側で月額は約 USD 0.24 と小さいこと、Terraform で作成も削除もコマンドで一度にできることは、理解してはいたが今回の演習で実際に確認できた。また、このアプリはインターネット検索ができず学習済みの内容だけで答えるのかと演習中に疑問に思い、追加の質問で尋ね、コードに検索の仕組みがないことを AI に確認してもらった。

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
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
