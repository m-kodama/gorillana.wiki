Welcome to the gorillana wiki!

## ブランチ運用

### featureブランチ
- developからfeatureブランチを切る
- feature/front|back/#X/hoge-hoge
  - front|back: フロントエンドはfront, バックエンドはback  
  - X: issue番号
  - hoge-hoge: 追加する機能が分かるブランチ名（ケバブケース）


### issueテンプレート
```
### issueクローズ条件
1つのファイルで定数を一元管理できるようにする

### 実装内容
- [ ] `namespace`を利用して呼び出し側で定数をimportして利用するようにする

### 備考
イメージは[こんな感じ](https://kakkoyakakko2.hatenablog.com/entry/2018/06/03/003000)
```