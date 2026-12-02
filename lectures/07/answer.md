# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：未記入（保存された plan の内容が確認時に食い違い、初回デプロイ時の結果と照合できないため）
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：未記入（同上。実施時の plan と確認できない内容は転記しない）

- STEP 4 の apply の最後の行：未記録（実施済みとの申告あり。出力原文は確認できず）
- STEP 4 の `cloudfront_distribution_id`：未記録（値を推測・取得していない）
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（実測値の要約。ログ原文の逐語転記ではありません）：

```text
実行日時: 2026-12-02 19:21:23 JST
モデル: us.amazon.nova-lite-v1:0
入力トークン数: 214
出力トークン数: 68
合計トークン数: 282
stopReason: end_turn
Duration: 2841.94 ms
Billed Duration: 3181 ms
Init Duration: 338.90 ms
Memory Size: 128 MB
Max Memory Used: 90 MB
```

- 気づき・疑問：未認証の API アクセスは HTTP/2 401 で拒否された。初回デプロイ時の plan・apply 出力原文と CloudFront の ID は手元に記録がなく、補完できなかった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2-2まで完了（AWSリソースの片付けは未実施）
- やったこと：AWSへ初回デプロイし、Cognitoでログインしてチャットアプリが動作すること、未認証のAPIアクセスがHTTP/2 401で拒否されること、CloudWatchでLambdaの実行ログを取得できること、`terraform state list`でリソース構成を確認できることを確認した。`model_id`をNova Microに変更して応答を比較後、Nova Liteへ復元した。さらにLLM接続先をGemini APIに変更し、plan・apply後にチャットの動作を確認した。発展2-1ではBlue/Green切り替え、切り戻し、ドリフト確認を行い、発展2-2では`maxTokens=16`のGreenをカナリア公開して品質基準未達を確認後、Version 1へ切り戻した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作：** 2026年12月2日19時21分23秒（JST）に `us.amazon.nova-lite-v1:0` を使用。入力 214、出力 68、合計 282 トークン。`stopReason` は `end_turn`。Lambda は Duration 2841.94 ms、Billed Duration 3181 ms、Init Duration 338.90 ms、Memory Size 128 MB、Max Memory Used 90 MB。これらの数値は実施者から共有された実測値で、ログ原文は保存されていない。
  - **公開範囲：** Cognito でログインしてチャットを利用。ログイン前の API アクセスは HTTP/2 401。画面の公開 URL は記載しない。サインアップ可否を個別に確認した結果は未記録。
  - **構成：** `terraform state list` で構成を確認。画面配信は CloudFront、画面ファイルは S3、認証は Cognito User Pool / User Pool Client、API は API Gateway（Cognito authorizer）、アプリ処理は Lambda、回答生成は Amazon Bedrock（Nova Lite）、実行ログは CloudWatch Logs。Terraform state の保存先にも S3 バケットを使用する。
  - **月額推論費用の試算：** AWS 公式の Amazon Bedrock 料金ページを参照。Amazon Nova Lite の単価は入力 100万トークンあたり $0.06、出力 100万トークンあたり $0.24 として計算した。
    - 月間質問数：100人 × 10回/日 × 20日 = 20,000回
    - 1回あたり：214 ÷ 1,000,000 × $0.06 + 68 ÷ 1,000,000 × $0.24 = $0.00002916
    - 月額：20,000 × $0.00002916 = **$0.5832**
    - Bedrock の推論料金のみ。Lambda、API Gateway、CloudFront、S3、CloudWatch Logs などの料金は含まない。
- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTはGemini接続の実装、plan実行時の認証エラーの分析、ログ分析と考察整理を支援した。基礎・実装・発展1では、コマンド実行、planの確認と承認、apply、アプリの動作確認、ログと実測値の確認を本人が行った。発展2-2ではGitHub Copilotのエージェントモードが、承認後のコマンド実行、plan/apply、エイリアスの呼び出し、ログ取得・集計を行った。本人は判断基準を設定し、各段階のplanと報告を確認して承認可否を判断し、カナリア後は切り戻しを選択した。発展2-2の操作やログ集計を本人が独立して再実行したわけではない。
- 気づき・疑問：保存された `day7.tfplan` の内容が確認時に一致せず、初回デプロイの plan として特定できなかった。apply の出力原文、CloudFront の ID、CloudWatch ログ原文も未確認のため記載していない。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/terraform/terraform.tfvars` の `model_id` を Nova Lite (`us.amazon.nova-lite-v1:0`) から Nova Micro (`us.amazon.nova-micro-v1:0`) に変更した。モデルによる応答時間、トークン数、回答内容の違いを確認するため。
- plan の差分（最後の行と、変わるリソース）：
  - 変更時：`Plan: 0 to add, 1 to change, 0 to destroy.`。`aws_lambda_function.chat` が in-place 更新。`MODEL_ID` が `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変更されることを本人が確認後、apply を実行した。
  - 復元時：`Plan: 0 to add, 1 to change, 0 to destroy.`。`MODEL_ID` が `us.amazon.nova-micro-v1:0` から `us.amazon.nova-lite-v1:0` に変更されることを本人が確認後、apply を実行した。
- 変更の前後の結果（同じ質問での違い）：新しい会話で、次の質問を同じ順番で送信した。3番目の質問時の結果を記録する。
  1. `こんちにわ`
  2. `おなかすいた`
  3. `これってまだ動き続けている？？`

  | 項目 | Nova Lite | Nova Micro |
  |---|---:|---:|
  | 入力トークン数 | 214 | 150 |
  | 出力トークン数 | 68 | 156 |
  | 合計トークン数 | 282 | 306 |
  | 実行時間 | 2841.94 ms | 1071.45 ms |
  | 最大メモリ使用量 | 90 MB | 90 MB |
  | コールドスタート | あり | なし |

  両モデルとも正常に回答した。Nova Lite は自身の動作状況を尋ねられたと解釈した一方、Nova Micro は質問の対象が不明確として追加情報を求めた。今回の実測では Nova Micro の実行時間は約 62.3%短かった。ただし、会話履歴とコールドスタートの有無が異なるため、この差をモデル自体の性能差とは断定できない。
- 戻し方と、戻した結果：`terraform.tfvars` の `model_id` を Nova Lite に戻し、plan で Lambda の環境変数だけが変更されることを確認してから apply を実行した。復元後、「こんにちは」を送り、正常に回答が生成されることを確認した。

  CloudWatch ログ：

  ```text
  2026-12-02T10:38:39.980000+00:00 Using model: us.amazon.nova-lite-v1:0
  ```

  復元後の実測値：入力 6 トークン、出力 28 トークン、実行時間 2546.10 ms、最大メモリ使用量 90 MB、`stopReason` は `end_turn`。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Amazon BedrockからGemini APIに変更。モデルは `gemini-3.5-flash-lite`。
- API の仕様（認証・リクエストとレスポンスの形）：認証をBedrockのIAMからAPIキー認証に変更し、APIキーは `x-goog-api-key` ヘッダーで送信。リクエストは `messages` / `content` から `contents` / `parts` に変更し、会話履歴の `assistant` はGemini向けに `model` に変換。レスポンスは `candidates[0].content.parts` のテキストを取得し、トークン数は `usageMetadata` から確認する。呼び出しにはPython標準ライブラリの `urllib.request` を使用した。
- API キーの渡し方：既存のAPIキーをAWS Secrets Managerに登録。TerraformではシークレットのARNのみを参照してLambda環境変数に渡し、Lambda実行ロールには対象シークレットだけへの `secretsmanager:GetSecretValue` 権限を付与した。Lambdaは取得したキーを実行環境内で再利用する。APIキー自体はTerraformやログに記載しない。不要になったBedrock用IAMポリシーは削除した。
- Terraform plan と apply：`Plan: 1 to add, 1 to change, 1 to destroy.`。Secrets Manager用IAMポリシーを追加し、Lambdaのコードと環境変数を更新、Bedrock用IAMポリシーを削除した。本人がplanを確認した後にapplyを実行した。
- 観測した失敗と、その原因・修正の根拠：Copilotによる `terraform plan` はAWS認証情報を取得できず、S3 backendへのアクセスに失敗した。本人のターミナルで `AWS_PROFILE` を設定してplanを再実行し、解消した。Gemini APIの接続失敗は観測していない。
- 動作の結果（Lambda のログなど）：CodespacesからのGemini API直接呼び出しに成功。AWS上のチャットアプリでも以下の質問を順に送り、すべて正常に回答が返ることを本人が確認した。

  1. `こんちにわ`
  2. `おなかすいた`
  3. `これってまだ動き続けている？？`

  Geminiの実測値：

  | 質問 | 入力トークン数 | 出力トークン数 | 実行時間 |
  |---:|---:|---:|---:|
  | 1 | 5 | 11 | 3059.99 ms |
  | 2 | 22 | 67 | 967.97 ms |
  | 3 | 98 | 31 | 1167.53 ms |

  最大メモリ使用量は3回とも92 MB。

  質問3の3モデル比較：

  | 項目 | Nova Lite | Nova Micro | Gemini |
  |---|---:|---:|---:|
  | 入力トークン数 | 214 | 150 | 98 |
  | 出力トークン数 | 68 | 156 | 31 |
  | 合計トークン数 | 282 | 306 | 129 |
  | 実行時間 | 2841.94 ms | 1071.45 ms | 1167.53 ms |
  | 最大メモリ使用量 | 90 MB | 90 MB | 92 MB |

  Nova Liteは自身の動作確認として回答し、Nova Microは質問対象の明確化を求めた。Geminiは自身の動作確認として回答し、直前の食事の話題にも言及した。今回の会話ではGeminiが自然に文脈を引き継いでいた。ただし、会話履歴、トークナイザー、コールドスタートの有無が異なり、測定回数も少ないため、モデル間の性能差は断定できない。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  - `git restore` で `simplechat/lambda/index.py` と `simplechat/terraform/lambda.tf` を戻し、`terraform.tfvars` の `model_id` をNova Liteに戻した。
  - planは `Plan: 1 to add, 1 to change, 1 to destroy.`。Bedrock用IAMポリシーの再作成、Gemini用IAMポリシーの削除、Lambdaのコードと環境変数の復元を確認してからapplyを実行した。
  - 復元後、チャットアプリで正常に回答が生成されることを確認した。CloudWatchでは2026年12月2日20時11分（JST）に `Using model: us.amazon.nova-lite-v1:0` を確認。
  - 復元後の実測値：入力4トークン、出力53トークン、実行時間2803.29 ms、最大メモリ使用量90 MB、`stopReason` は `end_turn`。
  - Secrets Managerのシークレットは最終的な片付けまで保持する。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  Greenへ切り替える条件：
  - エラー件数が0件。
  - 平均実行時間がBlueの2倍以内。
  - 質問に沿った回答が生成される。
  - Greenの測定回数が3回以上。
  - 平均実行時間の集計からコールドスタートを除外する。
- 2-1 Green の変更：BlueはVersion 1（Nova Lite）、GreenはVersion 2（Nova Micro）。エイリアスの振り分け割合はBlue 90%、Green 10%。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：エイリアス化 `Plan: 3 to add, 3 to change, 2 to destroy.`。カナリア `Plan: 0 to add, 2 to change, 0 to destroy.`。全面切り替え `Plan: 0 to add, 1 to change, 0 to destroy.`。切り戻し `Plan: 0 to add, 1 to change, 0 to destroy.`。
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：30回中Blueが24回、Greenが6回。ログ上のエラーは0件で、全30回とも `Hello` に対する適切な回答が生成された。コールドスタートは両バージョンで各1回。これを除外した平均実行時間はBlueが808.21 ms（23回）、Greenが421.92 ms（5回）で、GreenはBlueより47.8%短かった。平均出力トークン数はBlueが86.58、Greenが33.50。最大メモリ使用量は両方90 MB。
- 2-1 切り替えたか、切り戻したか、その理由：事前に設定した判断基準を満たしたと判断し、Greenへ全面切り替えした。切り替え後の30回はすべてVersion 2だった。ただし、挨拶のみの検証で複雑な質問への回答品質は未評価。また、HTTPステータスコードは直接集計していない。実行時間の差には出力トークン数の違いも影響していると考えられる。
- 2-1 切り戻しにかかった時間：Version 1へ切り戻し、切り戻し後の30回はすべてVersion 1だった。`terraform apply` の実測経過時間は12.815秒。planの作成時間とapply後の検証時間は含まない。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：AWS CLIからエイリアスの参照先をVersion 2へ直接変更した後、`terraform plan` で `function_version = "2" -> "1"` の差分を確認した。IaCによる一元管理を維持するためTerraformの設定を正としてapplyし、その後の `terraform plan` で `No changes` を確認して不一致が解消されたことを確認した。
- 2-2 使った AI と、指示（貼り付け）：GitHub Copilot のエージェントモードを使用した。この会話の冒頭で与えた発展2-2の指示全文：

    ````text
    Day7の発展2-2に取り組みます。

    まず `lectures/07/problem.md` の発展2-2の指示を確認し、それに従ってBlue/Greenデプロイを実施してください。

    作業ディレクトリは `simplechat/terraform` です。

    **現在の状態**

    - 発展2-1は完了済み
    - Terraform planでNo changesを確認済み
    - エイリアスliveはVersion 1（Nova Lite）を100%参照
    - 最新バージョンはVersion 2（Nova Micro）
    - canary_weight = 0

    **Greenの変更**

    - Blueと同じNova Liteを使用する
    - index.pyのmaxTokensを16に変更する
    - Blueとの差は最大出力トークン数だけにする
    - Greenへの振り分け割合は10%とする

    **判断基準**

    - エラー件数が0件であること
    - コールドスタートを除外した平均実行時間がBlueの2倍以内であること
    - 回答が途中で切れていないこと
    - ログのstopReasonがmax_tokensになっていないこと
    - Greenの測定回数が3回以上であること。不足時は30回の追加測定を行う

    **承認ポイント**

    ① デプロイ前

    実行先のAWSアカウントが想定どおりであることを確認し、Greenの変更、保存したTerraform planの件数、変更対象、削除・置き換えの有無を報告してください。私が「承認」と書くまでapplyしないでください。

    ② カナリア検証後

    承認されたplanを適用し、エイリアスを30回呼び出してください。

    バージョンごとの実行回数、エラー件数、平均実行時間、出力トークン数、stopReason、実際の回答内容を確認してください。

    判断基準に照らして、全面切り替えと切り戻しのどちらを推奨するか、理由とともに報告してください。私が判断するまで次に進まないでください。

    ③ 切り替え・切り戻し前

    私の判断に従って設定を変更し、Terraform planを保存してください。変更内容を報告し、私が「承認」と書くまでapplyしないでください。

    適用後、エイリアスの設定と30回の呼び出し結果を確認してください。

    **厳守事項**

    - 自動承認を使用しない
    - terraform applyには承認済みのplanファイルのみを渡す
    - -auto-approveを使用しない
    - terraform destroy、terraform stateの操作、force-unlock、AWS CLIによる設定変更を行わない
    - 変更対象はterraform.tfvarsとGreenの変更に必要なindex.pyのみとする
    - 既存のTerraform構成や他の課題の回答を変更しない
    - アカウントID、メールアドレス、認証情報、公開URLを報告に含めない
    - 想定外の変更やエラーが発生した場合は作業を停止する
    - answer.mdへの記録は実験終了後に別途指示する

    まずは承認ポイント①まで進め、報告してください。
    ````

- 2-2 ① デプロイの報告と、自分の判断：AWS STSで実行先を確認し、`allowed_account_ids` によるアカウント制限を確認した。BlueはVersion 1のNova Lite、Greenは同じNova Liteで `maxTokens` を16に変更し、振り分け割合をBlue 90%、Green 10%とした。planは `Plan: 0 to add, 2 to change, 0 to destroy.`。Lambda関数とエイリアスのみが変更対象で、削除・置き換えがないことを確認して適用を承認した。承認済みの保存plan適用後、GreenはVersion 3となった。
- 2-2 ② カナリアの状況の報告と、自分の判断：エイリアスを30回呼び出し、次の結果を確認した。

  | 項目 | Blue（Version 1） | Green（Version 3） |
  |---|---:|---:|
  | 実行回数 | 26 | 4 |
  | ログ上のエラー | 0 | 0 |
  | コールドスタート | 1 | 1 |
  | 平均実行時間（コールドスタート除外） | 755.14 ms（25回） | 401.03 ms（3回） |
  | 平均出力トークン数 | 77.12 | 16 |
  | stopReason | 全26回 `end_turn` | 全4回 `max_tokens` |
  | 最大メモリ使用量 | 90 MB | 90 MB |

  Greenの平均実行時間はBlueより約46.9%短かった。一方、Greenの回答は全4回で「Hello! How can I assist you today? If you have any questions or need」で途切れており、事前に設定した回答品質と `stopReason` の基準を満たさなかった。AIは切り戻しを提案し、自分も妥当と判断してVersion 1への切り戻しを選択した。
- 2-2 ③ 切り替えの報告と、自分の判断：切り戻しplanは `Plan: 0 to add, 1 to change, 0 to destroy.`。エイリアスの重み付け設定のみを削除し、主参照先Version 1は変更しない内容を確認して適用を承認した。適用後、エイリアスはVersion 1を100%参照し、30回の呼び出しもすべてVersion 1で実行された。その後の `terraform plan` は `No changes` となった。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：AWS認証情報が確認できなかった際、AIは作業を停止してAWSプロファイル名を質問し、指定後に続行した。Green用の保存plan作成では、最初のコマンドがシェルの引用符エラーで実行されず、AWS/Terraform操作が未実行であることを確認してから、引用を簡素化して再試行した。カナリア後のCloudWatchログ取得でもfilter patternの引用符の誤りで初回結果が空になったが、AIがパターンを修正して再取得した。

  ログ集計ではエラー件数をバージョン別ではなく全体で集計していた。今回は全体で0件だったため判定への影響はなかったが、エラーがあった場合にバージョンごとに正しく区別できない可能性がある。また、HTTPステータスコードは直接集計していない。

  2-1では自分でコマンド実行、設定変更、ログ分析を行ったが、2-2ではAIがこれらの操作と測定・分析を行い、自分は報告内容と判断基準を照らし合わせて承認の可否を判断した。AIにより操作の負担は軽減された一方、報告と実行内容を人間が確認する必要があると分かった。3回の承認ポイントでは、報告された範囲でルール違反は確認されなかった。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：完了（2026年12月2日）
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 37 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：削除完了。オブジェクトのバージョン49件、削除マーカー33件を削除した（バケット名は記載しない）。
- 発展1で手動作成したGemini用Secrets Managerシークレット：削除要求が正常に受理された。
- AWS CLIによる残存リソース確認：Lambda、S3、CloudFront、API Gateway、Cognito、CloudWatch Logs、Secrets Managerの各一覧に残存リソースがないことを確認した。
