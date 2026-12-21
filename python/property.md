# Python：property，把方法伪装成属性

```python
class Circle:
    def __init__(self, radius):
        self._radius = radius

    @property
    def radius(self):
        return self._radius

    @radius.setter
    def radius(self, value):
        if value < 0:
            raise ValueError("半径不能为负")
        self._radius = value

    @property
    def area(self):
        return 3.14159 * self._radius ** 2

c = Circle(2)
print(c.radius, c.area)  # 2 12.56636，像属性一样访问，不用加括号
c.radius = 3             # 走 setter 校验
# c.radius = -1          # ValueError
```

- 先写普通属性，等需要校验/计算时再升级成 property，调用方代码不用改。
- 只有 getter 没有 setter 就是只读属性，赋值会报错。
- 内部存储用带下划线的 `_radius`，避免和 property 本身同名造成递归。
