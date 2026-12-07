# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
function_name = "simplechat-chat"
runtime       = "python3.14"
handler       = "index.lambda_handler"
memory_size   = 128
timeout       = 30
MODEL_ID      = "us.amazon.nova-lite-v1:0"
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E1LBA3ABEQ1W55
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T03:09:58.516000+00:00 ... Using model: us.amazon.nova-lite-v1:0
2026-12-07T03:10:00.467000+00:00 ... Bedrock response: {"output": {"message": {"content": [{"text": "もちろんです。以下は第7回の演習・宿題「チャットアプリを AWS にデプロイする」の簡潔な演習内容です：..."}]}}}
2026-12-07T03:10:00.477000+00:00 ... REPORT RequestId: ... Duration: 3720.34 ms Billed Duration: 4084 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 362.72 ms
```

- 気づき・疑問：
  - Terraform の plan で作成予定のリソース数を確認してから apply することで、実行前に変更内容を把握できることが分かった。
  - AWS へのデプロイ後、認証なしで API にアクセスすると HTTP 401（Unauthorized）が返り、認証が必要であることを確認できた。
  - CloudWatch Logs から、使用した Bedrock のモデル名、AI の回答内容、処理時間やメモリ使用量を確認できることが分かった。
  - 今回は Amazon Nova Lite が使用されていた。AI の回答だけでなく、ログも確認することが大切だと感じた。
  - 疑問として、Bedrock の利用料金は入力・出力トークン数によってどの程度変わるのか、また実際の運用ではどのように監視すればよいのか気になった。


## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
     - Terraform で AWS 環境を構築した。
     - チャットアプリへのログインと動作を確認した。
     - 未ログイン時のアクセス制限を確認した。
     - CloudWatch Logs で実行ログを確認した。
     - `terraform state list` で AWS リソースを確認した。
     - Bedrock の利用料金をもとに月額料金を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
     - 動作確認：
          - 登録したメールアドレスとパスワードでログインできた。
          - ログイン後、チャットアプリを利用できることを確認した。
          - Lambda の実行ログから、以下の内容を確認した。
               - 使用モデル：Amazon Nova Lite（us.amazon.nova-lite-v1:0）
               - 入力トークン数：2,201
               - 出力トークン数：376
               - 合計トークン数：2,577
               - 実行時間：約3.72秒
     - 公開範囲・認証：
          - 登録したメールアドレスとパスワードでログインできることを確認した。
          - ログインしていない状態では、チャットアプリを利用できないことを確認した。
          - API に認証なしでアクセスした場合も、HTTP 401（Unauthorized）が返ることを確認した。
     - AWS の構成確認：
          - `terraform state list` を実行し、Terraform で管理している AWS リソースを確認した。
          - 主なリソースと役割は以下のとおり。
               - Amazon S3：チャットアプリの画面ファイルを保存する。
               - Amazon CloudFront：Web画面を配信する。
               - Amazon Cognito：ユーザー認証を行う。
               - Amazon API Gateway：チャットAPIへのリクエストを受け付ける。
               - AWS Lambda：チャットの処理を実行する。
               - Amazon Bedrock：生成AIによる回答を生成する。
               - Amazon CloudWatch Logs：Lambda の実行ログを保存する。
               - AWS IAM：Lambda などに必要な権限を設定する。
     - 月額試算：
          - 利用者数を100人、1人あたり1日10回、月20日利用すると仮定した。
          - 月間の質問数は、100人 × 10回 × 20日 = 20,000回とした。
          - Lambda の実行ログで確認したトークン数を、1回あたりの使用量として計算した。
               - 入力トークン数：2,201
               - 出力トークン数：376
          - Amazon Nova Lite の料金を以下のように仮定した。
               - 入力：100万トークンあたり0.06 USD
               - 出力：100万トークンあたり0.24 USD
          - 入力料金：
               - 2,201 × 20,000 ÷ 1,000,000 × 0.06 = 2.6412 USD
          - 出力料金：
               - 376 × 20,000 ÷ 1,000,000 × 0.24 = 1.8048 USD
          - Bedrock の推論料金の月額合計は約4.45 USDとなった。
          - なお、この金額には Lambda、API Gateway、CloudFront、S3、CloudWatch Logs などの料金は含まれていない。
          - 実際の料金は利用回数や会話履歴による入力トークン数の変化などによって異なる。
- AI ツールを使った箇所と、自分で確かめた範囲：
     - AI ツールを使って、Terraform の設定や実行ログの確認、課題の内容整理を行った。
     - AWS 環境の構築、ログイン、チャットの動作、認証制限は自分で実際に操作して確認した。
- 気づき・疑問：
     - Terraform を使うことで、複数の AWS リソースをまとめて構築できることが分かった。
     - ログイン認証によって、未ログインユーザーの利用を制限できることが分かった。
     - 利用回数やトークン数によって、生成AIの利用料金が変わることが分かった。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：
  - Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
  - バケット simplechat-tfstate-（アカウント ID 伏せ字）-us-east-1 を削除しました。