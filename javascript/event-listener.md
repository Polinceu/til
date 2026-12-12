# JS：事件监听，addEventListener 入门

```js
const btn = document.querySelector("#btn");

// 点一下按钮就执行
btn.addEventListener("click", () => {
  console.log("被点了");
});

// 事件对象：e.target 是实际被点的元素
document.querySelector("ul").addEventListener("click", (e) => {
  console.log("点了：", e.target.textContent);
});

// 监听一次就解绑：once 选项
btn.addEventListener("click", () => console.log("只执行一次"), { once: true });

// 解绑：要用同一个函数引用
function onMove(e) {
  console.log(e.clientX, e.clientY);
}
window.addEventListener("mousemove", onMove);
window.removeEventListener("mousemove", onMove);
```

- 别用 `onclick = ...` 这种写法，一个元素只能挂一个。
- 列表项很多时，把监听挂在父元素上，用 `e.target` 判断点的是谁。
- `removeEventListener` 必须传同一个函数，匿名函数解绑不掉。
