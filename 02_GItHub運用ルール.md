# プロジェクトのルール
## issue
- backlogのリンクを記載する
- 修正内容はbacklogに記載されているので、概略で良い

## PR
- issueのリンクを貼る
- レビューしていただきたい部分の詳細の記載

## commit message
基本的にAngularの[開発ガイド](https://github.com/angular/angular.js/blob/master/DEVELOPERS.md#type)に従い、プレフィックスを付ける。  

- feat: 新しい機能
- fix: バグの修正
- docs: ドキュメントの変更
- style: styleの変更
- refactor: リファクタリング
- perf: パフォーマンスに関すること
- test: テストの変更
- chore: 細かいこと、雑用

## ブランチのルール

### 削除タイミング
- margeしたら

### ブランチ命名規則

#### 開発用リポジトリ
- ブランチ名
  - プレフィックス/id/issueID/実装した機能の概略
- プレフィックス
  - feat: 新しい機能
  - fix: 修正全般
  - hotfix: 優先しなきゃいけないバグの修正