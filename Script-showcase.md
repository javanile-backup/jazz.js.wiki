# Script showcase

a collection of scripts for every king of situation

## Ultra-compact stack
run sequentially a lot of process chained by next-callback parameters, use it for scripting user-interface testing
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
