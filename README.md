# KintaiDem_Infra
勤怠アプリのインフラ

## TODO
- サービスロールの権限を直す
- キャッシュコントロールをちゃんとする
- デプロイ時のキャッシュクリア
- ベストプラクティス調べておく
## 前提
- S3バケットの作成
- サービスロールの作成
=>環境変数や変数に掃き出すようにする

aws cloudformation create-stack  --stack-name kintai-demo-pipeline --template-body file://./template.yaml --region ap-northeast-1