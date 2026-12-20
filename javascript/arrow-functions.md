# JS：箭头函数，短，但 this 不一样

```js
// 基础写法
const add = (a, b) => a + b;
console.log(add(2, 3)); // 5

// 一个参数可以省括号
const double = (n) => n * 2;

// 返回对象字面量要加括号，不然会被当成函数体
const makeUser = (name) => ({ name });

// 箭头函数没有自己的 this：它用的是外层作用域的 this
const obj = {
  name: "amy",
  greet() {
    setTimeout(() => console.log("你好，" + this.name), 100);
  },
};
obj.greet(); // 你好，amy
```

- 箭头函数没有自己的 `this`、`arguments`，也不能当构造函数用 `new`。
- 回调里想用外层 `this`，箭头函数是首选。
- 只有一个表达式时可以省大括号和 `return`。
