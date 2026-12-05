# 第7回 解答

## 演習

- 講座用 AWS の Student ロールを確認し、Terraform の plan は 36 to add, 0 to change, 0 to destroy。apply で 36 件を作成した。
- CloudFront の画面から Cognito でログインし、「クラウドのオートスケーリングとは何ですか？」への日本語の回答が返ることを確認した。未認証で API に POST すると HTTP 401 が返った。
- CloudWatch Logs（2026-12-05 00:40 UTC）：モデル us.amazon.nova-lite-v1:0、入力 22・出力 169・合計 191 トークン、Lambda Duration 3124.56 ms、最大メモリ 90 MB、初回 Init Duration 344.91 ms。終了理由 end_turn。
- AI の Codex が構築・検証・記録を補助し、受講者本人が新しいパスワードを設定しログインした。回答内容の表示と未認証 401 は Codex が確認した。

### Lambda の plan（主要項目）

- aws_lambda_function.chat: create、runtime python3.14、handler index.lambda_handler、メモリ128 MB、timeout 30秒。

## 宿題：基礎

- 公開範囲：画面は URL を知る人がアクセスできるが、利用には Cognito でのログインが必要。サインアップは開放されず、許可したアドレスの利用者のみログインできる。API も認証なしの呼び出しを 401 で拒否した。
- 構成：S3 と CloudFront が画面を保存・配信し、Cognito が利用者を認証、API Gateway が要求を受け、Lambda が Bedrock の Nova Lite を呼び出す。実行記録は CloudWatch Logs に出力する。Terraform の state は別の S3 バケットで管理した。
- 推論の月額試算：100 人 × 1 日 10 回 × 20 日 = 20,000 回。1 回あたり今回実測の入力 22・出力 169 トークンを仮定。Nova Lite のテキスト入出力単価をそれぞれ 100 万トークンあたり 0.06 USD・0.24 USD として、20,000 × (22 × 0.06 + 169 × 0.24) / 1,000,000 = **0.8376 USD／月**。会話履歴や質問・回答の長さによって変わる。Lambda、API Gateway、CloudFront、S3、CloudWatch 等は別途。無料枠適用前。
- 単価の参考：https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/ （最新価格は Bedrock 料金ページを確認）

## 片付け

片付け済み。確認した destroy plan は削除36件で、適用結果は 36 destroyed。state の管理対象が空であることを確認し、演習専用 state バケットも削除した。
