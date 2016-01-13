# Block scope

## let

```javascript
// block_scoping_let_04.js
'use strict';
function varTest() {
  var x = 31;
  if (true) {
    var x = 71;  // same variable!
    console.log(x);  // 71
  }
  console.log(x);  // 71
}

function letTest() {
  let x = 31;
  if (true) {
    let x = 71;  // different variable
    console.log(x);  // 71
  }
  console.log(x);  // 31
}
```

```javascript
// block_scoping_let_01.js
function run() {
    for (var a = 0; a < 5; a ++) {
        setTimeout(function() {
            console.log(a);
        },a * 1000);
    }

    // a = 100;
}
run();
```

```javascript
// block_scoping_let_02.js
function run() {
    for (var a = 0; a < 5; a ++) {
        setTimeout((function(a) {
            return function() {
                console.log(a);
            }
        })(a),a * 1000);
    }

    //a = 100;
}

run();
```

```javascript
// block_scoping_let_03.js
'use strict';
function run() {
    var a;
    for (let a = 0; a < 5; a ++) {
        setTimeout(function() {
            console.log(a);
        },a * 1000);
    }

    a = 100;
}

run();
```

### 
```javascript
'use strict';

var x;
let x; // Exception : SyntaxError: Identifier 'x' has already been declared
```

## const

```javascript
// 'use strict';
const a = 100;

a = 200;
console.log(a); // 100
```

```javascript
'use strict';
const a = 100;

a = 200;
console.log(a); // TypeError: Assignment to constant variable.
```