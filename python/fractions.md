# Python：fractions，精确的分数

```python
from fractions import Fraction

a = Fraction(1, 3)
b = Fraction(1, 6)
print(a + b)            # 1/2，自动约分
print(Fraction("0.75")) # 3/4，字符串小数也能转
print(float(a))         # 0.3333333333333333
print(a.numerator, a.denominator)  # 1 3

# limit_denominator：把浮点数近似成简单分数
print(Fraction(3.14159265).limit_denominator(100))  # 311/99
```

- 分数运算全程精确，不会有 0.1+0.2 那种尾巴。
- 分母为 0 直接抛 `ZeroDivisionError`。
- 适合比例、乐理、几何这类需要精确有理数的场景。
