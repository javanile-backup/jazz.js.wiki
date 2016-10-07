# Script showcase

a collection of scripts for every king of situation

## Ultra-compact stack
```javascript
const jj = require('jazz.js');

// ultra-compat stack
jj.script([
  a => ProcessTaskOneCallbackAtEnd(a),
  b => ProcessTaskTwoCallbackAtEnd(b),
  c => ProcessTaskThreeCallbackAtEnd(c),
  d => ProcessTaskFourCallbackAtEnd(d),
  e => ProcessTaskFiveCallbackAtEnd(e),
]);
```
