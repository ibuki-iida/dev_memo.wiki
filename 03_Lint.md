## lintとは
Androidアプリケーションのソースから潜在的なものも含めて問題を検出し、警告してくれる。  
（ざっくり言うとコードのチェック？テスト？してくれる）
[参考](https://developer.android.com/studio/write/lint?hl=ja)

## lintを回した結果の画面
こんな感じです  
今のところwarningが何個かあるけど、警告で止まってる（errorを出すレベルのものは0件）
<img width="1666" alt="Lint Report 2020-04-06 22-00-21" src="https://user-images.githubusercontent.com/51314950/78561226-4f38df00-7852-11ea-8a44-4a2fb64839b5.png">

## 確認方法
### コマンドで実行する場合
1. コマンドで `./gradlew lint` を実行する
2. 実行したら `HTML report to file:///Users/~省略~/reports/lint-results.html` がログに表示されるので、クリック（上のスクリーンショットはこっち）  
※ 現状CircleCIではlint-results.htmlは確認できません  
（lintで回した結果をCI上に保存する為、セキュリティ云々で報告＆セキュリティ上OKなのか確認して貰うのが手間のため）

### Android Studio上で実行する場合 [参考](https://qiita.com/konifar/items/aa4bc60c78163c3ec354)
1. 上にあるAnalyze > Inspect Code を選択する
2. OKをクリック  
  
どちらも基本的にはCIでerrorが起きたら確認すればOK  
（理想を言えばwarningも対応したけど、工数的に…）

# Ktlintを実行するには
1. コマンドで `./gradlew ktlint` を実行する