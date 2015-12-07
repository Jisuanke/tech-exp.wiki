# LESS Code Guide

## 标点符号

+ 关于缩进与空格
    * 缩进必须采用 4 个空格
    * 不要在行尾保留空白
    * 空格的使用规则：
        + 避免使用空格的情况：
            1. 小括号前后不应有空格：
                
                ```less
                // Bad
                .mixin-something( parameter )
                ```
                
                ```less
                // Good
                .mixin-something(parameter)
                ```
                
            2. 参数紧贴逗号前不应有空格：
                
                ```less
                // Bad
                transition: width 1s , height 3s;
                ```
                
                ```less
                // Good
                transition: width 1s, height 3s;
                ```
                
            3. 属性名与冒号之间不应有空格：
                
                ```less
                // Bad
                .some-class {
                    margin : 0 auto;
                }
                ```
                
                ```less
                // Good
                .some-class {
                    margin: 0 auto;
                }
                ```
                
        + 必须使用空格的情况：
            1. 在逗号后应有一个空格：
                
                ```less
                // Bad
                transition: width 1s,height 3s;
                ```
                
                ```less
                //Good
                transition: width 1s, height 3s;
                ```
                
            2. 花括号与选择符之间应有一个空格：
                
                ```less
                // Bad
                .some-class{
                }
                ```
                
                ```less
                // Good
                .some-class {
                }
                ```
                
            3. 属性名冒号与属性值之间应有一个空格：
                
                ```less
                // Bad
                .some-class {
                    margin:0 auto;
                }
                ```
                
                ```less
                // Good
                .some-class {
                    margin: 0 auto;
                }
                ```
                

+ 关于换行和空行
    * 多个选择符并列（即采用逗号隔开）时，选择符后紧跟逗号并换行
        
        ```less
        // Bad
        .a, .b, .c {
            margin: 0 auto;
        }
        ```
        
        ```less
        // Good
        .a,
        .b,
        .c {
            margin: 0 auto;
        }
        ```
        
    * 花括号紧跟选择符，后面换行
        
        ```less
        // Bad
        .a
        {
            margin: 0 auto;
        }
        ```
        
        ```less
        // Good
        .a {
            margin: 0 auto;
        }
        ```

+ 关于变量
    * 变量名必须用 `@foo-bar` 形式，不得使用 `@fooBar` 形式。
    
+ 关于 mixin
    * mixin 多参数时必须采用逗号作为参数分隔符
        
        ```less
        // Bad
        .class {
            .mixin-class(p1, p2);
        }
        ```
        
        ```less
        // Good
        .class {
            .mixin-class(p1; p2);
        }
        ```
        
    * 不被作为单独的规则使用的 mixin 后必须加括号，否则会被输出到编译后的文件中。
    * 不被作为单独的规则使用的 mixin 在调用时也必须加括号。
        
        ```less
        // bad
        .only-use-as-mixin {
            margin: 0 auto;
        }
        .some-class {
            .only-use-as-mixin;
        }
        ```
        
        ```less
        // good
        .only-use-as-mixin() {
            margin: 0 auto;
        }
        .some-class {
            .only-use-as-mixin();
        }
        ```

+ 私有属性前缀
    同一属性有不同私有前缀的，尽量按前缀长度降序书写，标准形式必须写在最后。
    且这一组属性以第一条的位置为准，尽量按冒号的位置对齐。
    
    ```less
    // Example
    .box {
        -webkit-transform: rotate(30deg);
           -moz-transform: rotate(30deg);
            -ms-transform: rotate(30deg);
             -o-transform: rotate(30deg);
                transform: rotate(30deg);
    }
    ```

+ 数值与单位
    * 当属性值为 0 时，必须省略可省的单位（长度单位如 px、em，不包括时间、角度等如 s、deg）
    * 当使用小于 1 的小数时，不得省略小数点前面的 0 。
    
    ```less
    // Bad
    .class {
        margin: 0px auto;
        font-size: .8rem;
    }
    ```
    
    ```less
    // Good
    .class {
        margin: 0 auto;
        font-size: 0.8rem;
    }
    ```
    
+ 颜色
    颜色尽量采用#rrggbb格式来写，可能的情况下尽量缩写为#rgb格式。
    
    ```less
    // Bad
    border-color: red;
    color: rgb(254, 254, 254);
    ```
    
    ```less
    // Good
    border-color: #f00;
    color: #fefefe;
    ```

+ 注释
    关于注释的规则见：[关于注释的那点事](https://github.com/Jisuanke/tech-exp/issues/4)
