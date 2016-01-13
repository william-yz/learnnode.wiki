# Ecmascript 6 in Nodejs

## ES5

### New functions of Object

* Object.create(prototype, decorator)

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


* Object.define(object, property, decorator)
```javascript
Object.defineProperty(o, 'sex', {
  value : 'M',
  writable : false,
  enumerable : false,
  configurable : false
});
```