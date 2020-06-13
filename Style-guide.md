## 命名規則

### ファイル名
パスカルケース(アッパーキャメルケース)にしましょう. (`SliderItem.js` ...)

### コンポーネント名
パスカルケース(アッパーキャメルケース)にしましょう. (`Header`, `Button` ....)

### 参照名
基本的にファイル名と同じ名前にしましょう.  
どうしてもできない理由があるときは別のやつでも大丈夫です.
```js
import Header from "./Header";
import Button from "./Button"; 
```

## Style
commit前にprettierでformatするようにしましょう.  
`npm run prettier-watch` を実行しているとファイルの保存時に自動でformatしてくれます.  
`npx run prettier --write src/**/*.js`を実行すると`.js`がついたファイルすべてをformatしてくれます.

## 参考
- https://qiita.com/yamadashy/items/e64762e407b8dd5e0247#%E5%91%BD%E5%90%8D%E8%A6%8F%E5%89%87

## その他
### 命名
- 今回のプロジェクトでは単数系や複数形が混在していて、そのまま変数名を単数・複数にするとパット見でわかりずらい。なので複数形は`hogeList`のようにListとかで複数ということを示すようにする