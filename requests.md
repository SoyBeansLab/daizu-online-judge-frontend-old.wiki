`requests/requests.js`をrequireして使用.(同ディレクトリのtest.jsを参照).

```js
const request = require("./requests.js").request;

// request(endpoint, method, payload, header)
```

### DEVELOPMENT MODE
`export DAIZU_MOCK=true`にすることでmockから擬似データを使用することができる.  
`export DAIZU_LOGGING_LEVEL`でlogを表示するレベルを指定可能.  
https://dev.classmethod.jp/node-js/node-js-log4js/