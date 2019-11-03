Welcome to the gorillana wiki!

## ブランチ運用

### featureブランチ
- developからfeatureブランチを切る
- feature/front|back/#X/hoge-hoge
  - front|back: フロントエンドはfront, バックエンドはback  
  - X: issue番号
  - hoge-hoge: 追加する機能が分かるブランチ名（ケバブケース）

---
## issueテンプレート
```
### issueクローズ条件  // issueをクローズするための条件を箇条書きで書く
- AをするとBができるようになる
- CをするとDが表示される

### 実装内容  // issueクローズ条件を満たすために実施すべき内容を箇条書きチェックボックスで書く
- [ ] Aを表示するためのコンポーネントを作成する
- [ ] BをCに修正する

### 備考  // その他、備考があれば書く
- AはBだがCではない
```