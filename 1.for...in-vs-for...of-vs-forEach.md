## for...in vs for...of vs forEach

1. `for...in`和`forEach`是 es5语法

   `for...of`是 es6语法

2. `for...in`可以遍历出原型上（prototype）的属性，`for...of`和forEach不可以

3. `for...in`既可以数组又可以遍历对象，`for...of`和`forEach`只能遍历数组

4. `for...in`遍历数组时，索引值为字符串类型


## eg: for...in vs Object.keys()

`for...in`和`Object.keys()`区别在于前者可以遍历出原型上的属性

可以通过hasOwnProperty方法判断对象自身属性中是否具有指定的属性