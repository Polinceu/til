# JavaScript：reduce，把数组折叠成一个值

```js
const nums = [1, 2, 3, 4];
const sum = nums.reduce((acc, n) => acc + n, 0);
console.log(sum); // 10

// 按类别分组计数
const fruits = ["apple", "banana", "apple", "orange", "banana", "apple"];
const count = fruits.reduce((acc, f) => {
  acc[f] = (acc[f] || 0) + 1;
  return acc;
}, {});
console.log(count); // { apple: 3, banana: 2, orange: 1 }

// 求最大值
console.log(nums.reduce((a, b) => Math.max(a, b))); // 4
```

- 第二个参数是初始值；不传时用第一个元素当初始值，空数组会直接报错，建议永远传。
- reduce 能实现 map/filter/分组，但可读性优先：简单变换用 map，过滤用 filter，累积计算才用 reduce。
- 回调里记得 return 累加器，漏了下一轮 acc 就是 undefined。
