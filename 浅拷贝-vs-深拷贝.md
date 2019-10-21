

## 浅拷贝
```js
function shallowCopy(obj){
  let copyObj = {}
  for(let key in obj) {
    copyObj[key] = obj[key]
  }
  return copyObj
}
```
```js
Object.assign();
```

方法一：
```js
function deepCopy(obj){
  return JSON.parse(JSON.stringify(obj));
}
```
方法一存在如下情况时无法深拷贝：
 - 不能复制function、正则表达式、Symbol
 - 循环引用对象


方法二：

```js


```