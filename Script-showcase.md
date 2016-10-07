```javascript
const jj = require('jazz.js');

jj.script([
  a => ProcessTaskOneCallbackAtEnd(a),
  b => ProcessTaskOneCallbackAtEnd(b),
  c => ProcessTaskOneCallbackAtEnd(c),
  d => ProcessTaskOneCallbackAtEnd(d),
  e => ProcessTaskOneCallbackAtEnd(e),
]);
```
