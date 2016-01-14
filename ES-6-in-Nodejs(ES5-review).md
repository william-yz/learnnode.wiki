## ES5

### 1. New functions of Object

#### Object.create(prototype, decorator)
* Code
```javascript
var o = Object.create({
  say: function () {
      console.log('my name is ' +this.name);
  },
  type : 'human'
},{
  'name': {
    value : 'William',
    writable : true,
    enumerable : true,
    configurable : true
  },
  'age': {
    enumerable : true,
    configurable : true,
    get : function() {
      return this._age + 1;
    },
    set : function(value) {
      if (Number.isInteger(value)) {
        this._age = value
      }
    }
  }
});
```
* Testing
```javascript
console.log(o);   // { name : 'William', age : [Getter/Setter]}
console.log(o.__proto__); // {say : [Function], type: 'human'}
o.say(); // my name is William

o.age = 10;
console.log(o.age);  //11
```


#### Object.defineProperty(object, property, decorator)
```javascript
Object.defineProperty(o, 'sex', {
  value : 'M',
  writable : false,
  enumerable : false,
  configurable : false
});
```

* Testing
```javascript
o.sex = 'F';
console.log(o.sex);  // 'M'
delete o.sex;
console.log(o.sex);  // 'M'
```

#### Object.keys()
```javascript
console.log(Object.keys(o));  // ['name', 'age']
```

#### Object.preventExtensions()/ Object.isExtensible()
```javascript
Object.preventExtensions(o);
console.log(Object.isExtensible(o));
o.home = 'xxx';
console.log(o.home);   //undefined
```

#### Object.seal() / Object.isSealed()  & Object.freeze() / Object.isFrozen()
* seal: preventExtensions and can not configurable
* freeze : can not writable


### 2. New functions of Array

```javascript
var arr = [1, 2, 3, 4, 5, 3];
```

#### Array.isArray()
```javascript
Array.isArray(arr); // true
```

#### Array.prototype.indexOf/lastIndexOf
```javascript
arr.indexOf(2); // 1
arr.lastIndexOf(3); // 5
```

#### Array.prototype.forEach(function(element, index, array))
  * Array.prototype.forEach : You can continue loop by using `return`(return/return false/return true) in callback function.
    * Problem : Can not break loop.

  * Ext.forEach : Using `return false;` to break from loop;
```javascript
arr.forEach(function(element, index, array) {
  retrun; // continue;
})

```

#### Array.prototype.every(function(element,index,array)) / .some(function(element,index,array))

```javascript
// true
console.log(arr.every(function(i) {
  return Number.isInteger(i);
}));

// false
console.log(arr.every(function(i) {
  return i % 2 === 0;
}));

// false
console.log(arr.some(function(i) {
  return i > 5;
}));

// true
console.log(arr.some(function(i) {
  return i % 2 === 0;
}));
```

#### Array.prototype.map
```javascript
var newArr = arr.map(function(i) {
  return i * 2;
});
console.log(newArr);  //[2, 4, 6, 8, 10, 6]
```

#### Array.prototype.filter
```javascript
var newArr = arr.filter(function(i) {
  return i % 2 === 0;
});
console.log(newArr);  // [2, 4]
```

#### Array.prototype.reduce
```javascript
var sum = arr.reduce(function(v1, v2) {
  return v1 + v2;
});
console.log(sum); // 18
```

### 3. Function.prototype.bind(scope, ...args)

#### use `this` in callback function
```javascript
var obj = {
  name : 'William',
  say : function() {
    setTimeout(function() {
      console.log(this.name);
    }, 1000);
  }
};
obj.say();  // undefined
```

```javascript
var obj = {
  name : 'William',
  say : function() {
    var self = this;
    setTimeout(function() {
      console.log(self.name);
    }, 1000);
  }
};
obj.say();
```

#### Using `bind` function
```javascript
var obj = {
  name : 'William',
  say : function() {
    setTimeout(function() {
      console.log(this.name);
    }.bind(this), 1000);
  }
};
obj.say();
```

```javascript
function onclick(event) {
  console.log(this.name + event)
}
var a = {name : 'william'};

onclick.apply(a,['click']);
onclick.call(a,'click');

//a.onclick('click')
onclick.bind(a, 'click')();
```