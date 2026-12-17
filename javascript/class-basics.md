# JS：class，写个类其实就是语法糖

```js
class Animal {
  constructor(name) {
    this.name = name;
  }
  speak() {
    console.log(`${this.name} 叫了一声`);
  }
}

class Dog extends Animal {
  speak() {
    console.log(`${this.name}：汪汪！`);
  }
}

const d = new Dog("阿黄");
d.speak(); // 阿黄：汪汪！
console.log(d instanceof Animal); // true
```

- `constructor` 是初始化的地方，属性一般都在里面挂到 `this` 上。
- `extends` 继承父类，子类重写方法就覆盖父类的。
- class 只是原型链的语法糖，本质还是原型继承。
