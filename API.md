- [cn2an.cn2an](#cn2ancn2an)
- [cn2an.cn2an](#cn2anan2cn)

## cn2an.cn2an

```python
cn2an.cn2an(inputs=None, mode="strict")
```

### Args:

- **inputs** _`str`_: 待转化输入数据，最大支持`万亿兆`。
- **mode** _`enum:str`_: 数据转化的模式。
  1. strict: 严格模式；
  2. normal: 正常模式；
  3. smart: 智能模式（开发中，暂不能使用）。

### Returns:

- **output** _`int|float`_ : 转化后的输出数据。

### Raises:

- `ValueError`: 当数据不在规定的模式范围内时，抛出异常。

### Examples:

```python
import cn2an

# 在 strict 模式下，只有严格符合的才可以进行转化
output = cn2an.cn2an("一百二十三", "strict")
# or output = cn2an.cn2an("一二三")
print(output)
# 123

# 在 normal 模式下，还可以将 一二三 进行转化
output = cn2an.cn2an("一二三", "normal")
print(output)
# 123

# 在 smart 模式下，还可以将混合描述的 1百23 进行转化（开发中，暂不能使用）
output = cn2an.cn2an("1百23", "smart")
print(output)
# 123

# 全模式支持负数
output = cn2an.cn2an("负一百二十三")
print(output)
# -123
```

## cn2an.an2cn

```python
cn2an.an2cn(inputs=None, mode="low")
```

### Args:

- **inputs** _`int|float|str`_: 待转化输入数据，最大支持`10*32`。。
- **mode** _`enum:str`_: 数据转化的模式。
  1. low: 小写模式；
  2. up: 大写模式；
  3. rmb: 人民币模式；
  4. smart: 智能模式（开发中，暂不能使用）。

### Returns:

- **output** _`str`_ : 转化后的输出数据。

### Raises:

- `ValueError`: 当数据不在规定的模式范围内时，抛出异常。

### Examples:

```python
import cn2an

# 在 low 模式下，数字转化为小写的中文数字
output = cn2an.an2cn("123", "low")
# or output = cn2an.an2cn("123")
print(output)
# 一百二十三

# 在 up 模式下，数字转化为大写的中文数字
output = cn2an.an2cn("123", "up")
print(output)
# 壹佰贰拾叁

# 在 rmb 模式下，数字转化为人民币专用的描述
output = cn2an.an2cn("123", "rmb")
print(output)
# 壹佰贰拾叁元整

# 在 smart 模式下，可以将混合描述数字转化为小写的中文数字（开发中，暂不能使用）
output = cn2an.an2cn("1百23", "smart")
print(output)
# 一百二十三

# 全模式支持负数
output = cn2an.cn2an("-123")
print(output)
# 负一百二十三
```