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

## 字符串截取

```
/**
 * 返回字符的字节长度（汉字算2个字节）
 * @param {string}
 * @returns {number}
 */

var getByteLen = function (val) {
    var len = 0;
    for (var i = 0; i < val.length; i++) {
        if (val[i].match(/[^\x00-\xff]/ig) != null) //全角
            len += 2;
        else
            len += 1;
    };
    return len;
}
var sAbc = '1a啊啊22飞3地方a';
var ol = getByteLen(sAbc);
alert('直接用length取得的字节长度：' + sAbc.length);
alert('通过getByteLen()方法取得的字节长度：' + ol);


/**
 * 返回字符的字节长度（汉字算2个字节）
 * @param {string}{number}
 * @returns {string}   +'...'
 */

var cutStrForNum = function (str, num) {
    var len = 0;
    for (var i = 0; i < str.length; i++) {
        if (str[i].match(/[^\x00-\xff]/ig) != null) //全角
            len += 2;
        else
            len += 1;
    }
    if (len >= num) {
        newStr = str.substring(0, num) + "...";
    }
    return newStr;
}
var sAbc = '1a啊啊22飞3地方a';
alert(cutStrForNum(sAbc, 3));
```

## array append

https://stackoverflow.com/questions/351409/how-to-append-something-to-an-array

```
// initialize array
var arr = [
  "Hi",
  "Hello",
  "Bonjour"
];

// append new value to the array
arr.push("Hola");

console.log(arr);

// initialize array
var arr = ["Hi", "Hello", "Bonjour", "Hola"];

// append multiple values to the array
arr.push("Salut", "Hey");

// display all values
for (var i = 0; i < arr.length; i++) {
  console.log(arr[i]);
}

```
## get random element value from array
```
const colors = [
    '#FFFFFF', 
    '#F06B4F', 
    '#F2AE52', 
    '#B0CD6D', 
    '#A33120'
];
function randomColor(colors) {
   return colors[Math.floor(Math.random() * colors.length)];
}
randomColor(colors); // #B0CD6D ;)
```
