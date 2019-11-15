所有的对象都拥有__proto__属性，它指向对象构造函数的prototype属性

```
let obj = {}
obj.__proto__ === Object.prototype // true

function Test(){}
var test = new Test()
test.__proto__ == Test.prototype // true
```
所有的函数都同时拥有__proto__和protytpe属性,函数的__proto__指向自己的函数实现,函数的prototype是一个对象,所以函数的prototype也有__proto__属性,指向Object.prototype
```
function func() {}
func.prototype.__proto__ === Object.prototype // true
```

Object.prototype.__proto__指向null

typeof null == Object