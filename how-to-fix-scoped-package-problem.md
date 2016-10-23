in `sinopia/lib/up-storage.js`
change code on line number 10

```js
var encode         = function(thing) { return encodeURIComponent(thing).replace(/^%40/, '@'); };
```

source: https://github.com/rlidwka/sinopia/issues/399#issuecomment-216758995