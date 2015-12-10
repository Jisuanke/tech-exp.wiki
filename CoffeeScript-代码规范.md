# CoffeeScript Style Guide

### 标点符号
---
- 关于逗号

当对象（或数组）的属性（元素）作为单独一行列出时，避免在换行符前使用逗号:

```coffee
# good
foo = [
    'some'
    'string'
    'values'
]
bar:
    label: 'test'
    value: 87

# bad
foo = [
    'some',
    'string',
    'values'
]
bar:
    label: 'test',
    value: 87
```
- 关于冒号

对象和函数（函数也是一种对象）的属性和方法名后面应紧跟`:`，冒号和后面的属性值及具体方法实现应该留有一个空格。

```coffee
# good
person:
    name: jisuanke
    position: beijing

# bad
person:
    name:jisuanke
    position :beijing
```

- 关于空格
  - 缩进必须采用4个空格。
  - 不要在任何一行保留行尾空白。
  - 表达式里的空格
    - 避免使用空格的情况：
         - 紧贴着圆括号、方括号和大括号内部

            ```coffee
$('body') # good
$( 'body' ) # bad
            ```

         - 紧贴逗号前

            ```coffee
console.log x, y # good
console.log x , y # bad
            ```


    - 建议使用空格的情况：
        在下列二元操作符的左右两边都保留 **一个空格**
         - 赋值运算符：`=` *注意：这同样适用于函数定义中的默认参数*
        ```coffee
test: (para = null) -> # good
test: (para=null) -> # bad
        ```
         - 自增运算符：`+=`、`-=` 等等。
         - 比较运算符：`==`、`<`、`>`、`<=`、`>=`、`unless` 等等。
         - 算术运算符：`+`、`-`、`*`、`/` 等等。
         - *以上操作符两边的空格不要多于一个*
- 关于括号

紧贴着圆括号、方括号和大括号内部不要留有空格


### 空行
---

- 判断体前后、循环块前后、注释后、函数体前后应该留有空行

```coffee
# i am comments
# blank line
for item in array
    results.push item.name
# blank line
```


### 判断语句
---

- 用 `unless` 去代替 `if not`
- 用 `if...else...` 去代替 `if not...else...`
- 代码较短时只写一行：`return 1 if a is 3`

```coffee
return a if a is b # good

if a is b
    return a #bad
```

- 省略 `true`、`false`

```coffee
if a # good
if a is true # bad
```

### 循环
---

- 循环块前后应该留空行。
- 尽可能的使用列表解析

```coffee
result = (item.name for item in array)
```

- 还可以过滤结果
```coffee
result = （item for item in array when item.name is "test")
```

- 遍历对象的键值
```coffee
object = one: 1, two: 2
alert("#{key} = #{value}") for key, value of object
```

### 函数
---

*以下这些准则同样适用于类中的方法*

当声明一个带参函数时，应在参数列表的右圆括号后空出一个空格：
```coffee
foo = (arg1, arg2) -> # good
foo = (arg1, arg2)-> # bad
```

除非以下情况，函数调用时不应使用圆括号：

1. $ 选择器

    ```coffee
    # 以下方法均可
    $('#some-id')
    $ '#some-id'
    ```

2. 行内链式调用时位于中间的函数

    ```coffee
    $('#some-id').css('height', 100).prop 'some-prop' # good
    $('#some-id').css('height', 100).prop('some-prop') # bad
    ```

3. 无参数的函数

    ```coffee
    some_func()
    ```

4. 函数后紧跟 `is/isnt`, `and/or` 时

    ```coffee
    if some_func(variable) is some_thing
        do_something()
    ```

当函数链式调用，却在一行放不下时，则把每个函数调用都另起一行，且都缩进一级：
```coffee
[1..3]
    .map (x) -> x * x
    .concat [10..12]
    .filter (x) -> x < 11
    .reduce (x, y) -> x + y
```

### 字符串
---

- 用字符串插值代替字符串连接符：
```coffee
"this is an #{adjective} string" # good
"this is an " + adjective + " string" # bad
```
- 最好用单引号（`''`）而不是双引号（`""`），除非是字符串插值。

### 数值、对象
---

- 当对象（或数组）的属性（或元素）作为单独一行列出时，避免在换行符前使用逗号。如下：
```coffee
# good
foo = [
    'some'
    'string'
    'values'
]
bar:
    label: 'test'
    value: 87

# bad
foo = [
    'some',
    'string',
    'values'
]
bar:
    label: 'test',
    value: 87
```

### 注释
---

请参考这里：[关于注释那点事](https://github.com/Jisuanke/tech-exp/issues/4)

