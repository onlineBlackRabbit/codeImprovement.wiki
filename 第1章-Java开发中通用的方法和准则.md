建议1：不要在常量河变量中出现易混淆的字母

* 包名：全小写。``
* 类名：首字母全大写。
* 常量：全部大写并用下划线分割。
* 变量：驼峰命名法。

```
package com.company;

/**
 * 数字后跟小写字母l的问题
 */
public class Client {
    public static void main(String[] args) {
        long i = 1l;
        System.out.println("i的两倍是：" + (i + i));
    }
}
````
输出结果：i的两倍是：2

注意：字母"l"作为长整型标志时务必大写。