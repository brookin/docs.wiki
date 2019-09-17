## 判断是否是数字

```
var str = "37";
if (process.argv[2] !== undefined) {
    str = process.argv[2]
}

var n = Number(str);
var out = ""
if (isNaN(n)) {
    out="is not a number"
} else {
    out="is a number"
}
console.log(str+" : "+out);
```

usage:
```
$ node is_number.js header
header : is not a number
 node is_number.js 7777
7777 : is a number
```

注意：在 JavaScript 中，对于省略写法（如：".3"、"-.3"）、科学计数法（如："3e7"、"3e-7"）、十六进制数（如："0xFF"、"0x3e7"）均被认定为数字格式，这类字符串都可以用 Number 转化成数字。

isNaN() 返回一个 Boolean 值，指明提供的值是否是 NaN ，NaN 的意思是 not a number（不是一个数字）。

## 数组变量是否设置

```
if(typeof array[name] !== 'undefined') {
    alert("Has var");
} else {
    alert("Doesn't have var");
}
```

```
if (key in array)
```

## 数组定义

```
var assoc_pagine = new Array();
assoc_pagine["home"]=0;
```

