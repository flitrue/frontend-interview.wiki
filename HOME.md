## 前端面试常见问题

### 异步加载脚本文件

```js
function a(){// loadScript // 执行方法}
a.then()
```

### 实现find方法

> 实现一个函数 find(obj, str)，满足:
> 如var obj = {a:{b:{c:1}}};
> find(obj,'a.b.c') //1
> find(obj,'a.d.c') //undefined 