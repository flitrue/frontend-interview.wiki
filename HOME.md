## 前端面试常见问题

### 异步加载脚本文件

```js
function loadScript(src) {
  return new Promise((resolve, reject) => {
    var script = document.createElement("script");
    script.src = src;
    document.body.appendChild(script);
    script.addEventListener('load', () => {
      resolve()
    })
    script.onerror = function() {
      reject('load script error')
    }
  })
}
```

### 实现find方法

> 实现一个函数 find(obj, str)，满足:  
> 如var obj = {a:{b:{c:1}}};  
> find(obj, 'a.b.c') //1  
> find(obj, 'a.d.c') //undefined   
```js
function find(obj, str) {
  let arr = str.split('.');
  let newObj = obj
  for(let i = 0; i < arr.length; i++) {
    console.log(newObj[arr[i]])
    let value = newObj[arr[i]];
    if (value) {
      newObj = value;
    } else {
      return undefined
    }
  }
  return newObj
}

var obj = {a:{b:{c:1}}};
console.log(find(obj,'a.b.c')); // 1
```