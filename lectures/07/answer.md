# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

terraform output -raw cloudfront_distribution_id; echo ""

curl -i -s -X POST "$(terraform output -raw chat_api_endpoint)" \
  -H 'Content-Type: application/json' \
  -d '{"message":"hello","conversationHistory":[]}' | head -n 20

aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 60m \
  --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
EQZILL2DXSXUU
HTTP/2 401 
content-type: application/json
content-length: 26
date: Tue, 01 Dec 2026 12:45:36 GMT
x-amz-apigw-id: HtMppG05IAMEsPw=
x-amzn-requestid: cffaf601-d8b7-41a4-b30e-140dac4dc90c
access-control-allow-origin: *
access-control-allow-headers: Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token
x-amzn-errortype: UnauthorizedException
x-cache: Error from cloudfront
via: 1.1 c7a802893bc68e0ee542d0b18d692fce.cloudfront.net (CloudFront)
x-amz-cf-pop: SIN2-P9
x-amz-cf-id: Vh51txtFtFC8hprz2YIXAdDE-v7DvsXHtZIYnETVPAxsSJP5_qINew==

- STEP 3 の plan の最後の行：`Plan: 1 to add, 0 to change, 1 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text

```

- STEP 4 の apply の最後の行：
(aie2026-exercises) @suzusawa2011 ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ terraform apply day7.tfplan
aws_cognito_user.allowed[0]: Destroying... [id=us-east-1_kCPwCPyQa/navysapphire9@google.com]
aws_cognito_user.allowed[0]: Destruction complete after 1s
aws_cognito_user.allowed[0]: Creating...
aws_cognito_user.allowed[0]: Creation complete after 1s [id=us-east-1_kCPwCPyQa/navysapphire9@gmail.com]
Releasing state lock. This may take a few moments...

Apply complete! Resources: 1 added, 0 changed, 1 destroyed.

Outputs:

api_gateway_url = "https://4g70zxqw2b.execute-api.us-east-1.amazonaws.com/prod/"
aws_account_id = "053038338791"
aws_region = "us-east-1"
chat_api_endpoint = "https://4g70zxqw2b.execute-api.us-east-1.amazonaws.com/prod/chat"
chat_lambda_function_name = "simplechat-chat"
cloudfront_distribution_id = "EQZILL2DXSXUU"
cloudfront_url = "https://d1eid6hh5wh92r.cloudfront.net"
model_id = "us.amazon.nova-lite-v1:0"
user_pool_client_id = "52odphq2fhjlmhod7u2mjbf3ic"
user_pool_id = "us-east-1_kCPwCPyQa"
website_bucket_name = "simplechat-web-038d46d0cc15e6c7e10b912cd8"
(aie2026-exercises) @suzusawa2011 ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07)


- STEP 4 の `cloudfront_distribution_id`："EQZILL2DXSXUU"

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
2026-12-01T13:01:09.855000+00:00 2026/12/01/[$LATEST]2744cd637acd4428aca59b521ec83e97 Using model: us.amazon.nova-lite-v1:0
2026-12-01T13:01:11.693000+00:00 2026/12/01/[$LATEST]2744cd637acd4428aca59b521ec83e97 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、私は最新の気象情報にアクセスする機能がありません。今日の天気を確認するには、お住まいの地域の気象予報をスマートフォンやコンピューター、あるいはテレビの天気予報などでご確認ください。具体的な地域名を教えていただければ、一般的な天気予報サイトで調べることも可能です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 81, "totalTokens": 88, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T13:01:11.695000+00:00 2026/12/01/[$LATEST]2744cd637acd4428aca59b521ec83e97 REPORT RequestId: 7d78cc4f-c996-43ce-b98f-2b9aaed89ad5    Duration: 3756.39 ms    Billed Duration: 4167 ms  Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 409.76 ms

```text

```

- 気づき・疑問：Terraform の plan で差分や置き換え（forces replacement）を事前に確認してから apply することで、意図しない変更を防げることを実感した。未認証の API 呼び出しは HTTP/2 401 で拒否され、認証後に送信した質問では Lambda 経由で Bedrock（us.amazon.nova-lite-v1:0）が呼ばれ、トークン数や実行時間（コールドスタートの Init Duration 含む）を CloudWatch Logs から確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎

- やったこと：第7回演習のAWSデプロイ・動作確認の仕上げと、lectures/07/answer.md への「演習」および「宿題（基礎）」の記録作成。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

- 動作：
  - タイムスタンプ：`2026-12-01T13:01:09.855000+00:00` 〜 `13:01:11.695000+00:00`（UTC）
  - 使用モデル：`us.amazon.nova-lite-v1:0`
  - トークン数（`usage`）：入力 `7` tokens / 出力 `81` tokens / 合計 `88` tokens（`cacheReadInputTokenCount: 0`、`cacheWriteInputTokenCount: 0`）
  - 実行時間・リソース（`REPORT`）：`Duration: 3756.39 ms`、`Billed Duration: 4167 ms`（初回起動時のコールドスタート `Init Duration: 409.76 ms` を含む）、`Memory Size: 128 MB`、`Max Memory Used: 90 MB`
  - 応答確認：天気情報に関する質問に対して、アクセス不可である旨と確認方法の案内文（`stopReason: "end_turn"`）が正常に返ることを確認した。
- 公開範囲：
  - 画面の URL（CloudFront）：認証画面が表示されるが、サインアップ（新規登録タブ）は無効化されており、`terraform.tfvars` の `allowed_emails` に登録されたメールアドレスのみがログイン可能。
  - API（API Gateway）：Cognito 認証トークンなしでの呼び出しは `HTTP/2 401`（`UnauthorizedException`）で拒否されることを確認済み。未認証利用者は Lambda に到達せず、バックエンド推論も実行されない。
- 構成（`terraform state list` で確認できる主なリソースと役割の対応）：
  - 画面配信（CDN）：`aws_cloudfront_distribution`
  - 画面ファイル保存・配信元：`aws_s3_bucket`（静的ホスティング用バケット）
  - 認証基盤：`aws_cognito_user_pool`、`aws_cognito_user_pool_client`、`aws_cognito_user`
  - API 入口：`aws_api_gateway_rest_api`、`aws_api_gateway_deployment`、`aws_api_gateway_stage` 等
  - アプリ処理：`aws_lambda_function.chat`（Python 実装 `simplechat/lambda/index.py`）および IAM ロール・ポリシー
  - 推論モデル：Amazon Bedrock（`us.amazon.nova-lite-v1:0`）
  - ログ：Amazon CloudWatch Logs（`/aws/lambda/simplechat-chat` のロググループ）
  - state 保存先：Terraform state 管理用の S3 バケット（`backend.hcl` で指定）
- 月額試算（推論コスト・無料利用枠考慮前）**：
  - 前提条件：
    - 月間質問数：20,000 回/月（例：100 人 × 1 日 10 回 × 20 日）
    - 1 回あたりのトークン数：今回の実測値（入力 `7` tokens、出力 `81` tokens）をベースに算出（会話履歴が長くなると入力トークン数は増加する前提）
    - モデル単価（Amazon Nova Lite）：入力 `$0.06` / 100万トークン、出力 `$0.24` / 100万トークン
  - 月間トークン量：
    - 入力：`20,000 回 × 7 tokens = 140,000 tokens`（`0.14M tokens`）
    - 出力：`20,000 回 × 81 tokens = 1,620,000 tokens`（`1.62M tokens`）
  - 推論の月額計算：
    - 入力費用：`0.14 × $0.06 = $0.0084`
    - 出力費用：`1.62 × $0.24 = $0.3888`
    - 合計（推論月額）：`$0.0084 + $0.3888 = $0.3972`（約 `$0.40/月`）
  - 補足：上記は Bedrock 推論のみの試算であり、このほか Lambda（実行時間・リクエスト数）、API Gateway、CloudFront、S3、CloudWatch Logs にも利用量に応じた料金が発生する。

- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使った箇所：AWS SSO ログインやデバイスコード認証エラー（`127.0.0.1` コールバック拒否）の切り分け、Git ブランチ操作と `terraform.tfvars` 更新手順の整理、`answer.md`（「演習」「宿題・基礎」）の記録文面・月額試算の計算整理。
  - 自分で確かめた範囲：Codespaces 上での `aws configure sso --use-device-code` / `aws sso login` / `aws sts get-caller-identity` による認証確認、`lec07` ブランチへの切り替え、`terraform.tfvars` の `allowed_emails` 修正と `terraform plan` / `terraform apply` の実行・出力確認、招待メールでの仮パスワードログインとチャット画面からの質問送信、`curl` による未認証 `401` 応答の確認、CloudWatch Logs（`/aws/lambda/simplechat-chat`）での実測ログ確認。

- 気づき・疑問：
  - `terraform.tfvars` のメールアドレス誤記を修正して再 `plan` した際、既存の Cognito ユーザーが置き換え（`forces replacement`：`1 to add, 0 to change, 1 to destroy`）になることが明示され、適用前に影響範囲を把握できる点が有用だった。
  - 認証なし API 呼び出しが `HTTP/2 401` で遮断される一方、認証後の質問では Lambda 経由で Bedrock（`us.amazon.nova-lite-v1:0`）が呼ばれ、コールドスタート（`Init Duration`）や入出力トークン数、実行時間をログから直接確認できた。
  - 今回の短文応答（入力 7 / 出力 81 トークン）では推論月額が約 `$0.40/月`（月 20,000 回・無料利用枠控除前）と試算できたが、会話履歴が長くなる場合や Bedrock 以外の AWS リソースの利用量が増える場合は、前提条件を分けて見直す必要がある。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
