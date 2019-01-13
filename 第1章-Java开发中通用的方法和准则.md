# 建议1：不要在常量河变量中出现易混淆的字母

* 包名：全小写。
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

# 建议2：莫让常量蜕变成变量
```
package com.company;

import java.util.Random;

public class Client {
    public static void main(String[] args) {
        System.out.println("常量会变哦：" + Const.RAND_CONST);
    }
}

/*接口常量*/
interface Const {
    // 这还是常量吗？
    public static final int RAND_CONST = new Random().nextInt();
}
```
注意：务必让常量的值在运行期间保持不变。

# 建议3：三元操作符的类型务必一致
```
package com.company;

public class Client {
    public static void main(String[] args) {
        int i = 80;
        String s = String.valueOf(i < 100 ? 90 : 100);
        String s1 = String.valueOf(i < 100 ? 90 : 100.0);
        System.out.println("两者是否相等：" + s.equals(s1));
    }
}
```
结果：两者是否相等：false

* 三元操作符类型的转换规则：
* 若两个操作数不可转换，则不做转换，返回值为Object类型。
* 若两个操作数市明确类型的表达式（比如变量），则按照正常的而进制数字来转换，int类型转换为long类型，long类型转换为float类型等。
* 若两个操作数中有一个市数字S，另外一个是表达式，且其类型标记为T，那么，若数字S在T的范围内，则转换为T类型；若S超出了T类型的范围，则T转换为S类型。
* 若两个操作数都是直接量数字，则返回值类型为范围较大者。

# 建议4：避免带有变长参数的方法重载
变长参数遵循的规则：变长参数必须是方法中的最后一个参数；一个方法不能定义多个变长参数。
```
package com.company;

import java.text.NumberFormat;

public class Client {

    // 简单折扣计算
    public void callPrice(int price, int discount) {
        float knowdownPrice = price * discount / 100.0F;
        System.out.println("简单折扣后的价格是：" + formateCurrency(knowdownPrice));
    }

    // 复杂多折扣计算
    public void callPrice(int price, int... discounts) {
        float knockdownPrice = price;
        for (int discount : discounts) {
            knockdownPrice = knockdownPrice * discount / 100;
        }
        System.out.println("复杂折扣后的价格是：" + formateCurrency(knockdownPrice));
    }

    // 格式化成本的货币形式
    private String formateCurrency(float price) {
        return NumberFormat.getCurrencyInstance().format(price / 100);
    }

    public static void main(String[] args) {
        Client client = new Client();
        // 499的货物，打75折
        client.callPrice(49900, 75);
    }
}
```
结果：简单折扣后的价格是：￥374.25

# 建议5：别让null值和空值威胁到变长方法
```
package com.company;

public class Client {

    public void methodA(String str, Integer... is) {
    }

    public void methodA(String str, String... strs) {
    }

    public static void main(String[] args) {
        Client client = new Client();
        client.methodA("China", 0);
        client.methodA("China", "People");
        client.methodA("China");
        client.methodA("China", null);
    }
}
```
结果：编译通不过。
```
    public static void main(String[] args) {
        Client client = new Client();
        String[] strs = null;
        client.methodA("China", strs);
    }
```
这样修改后便可以编译通过。

# 建议6：覆写变长方法也循规蹈矩
覆写必须满足的条件：
* 重写方法不能缩小访问权限。
* 参数列表必须与被重写方法相同。
* 返回类型必须与被重写方法的相同或是其子类。
* 重写方法不能抛出新的异常，或者超出父类范围的异常，但是可以抛出更少、更有限的异常，或者不抛出异常。
```
package com.company;

public class Client {

    public static void main(String[] args) {
        Base base = new Sub();
        base.fun(100, 50);
        Sub sub = new Sub();
        sub.fun(100, 50);
    }

    // 基类
    class Base {
        void fun(int price, int... discounts) {
            System.out.println("Base......fun");
        }
    }

    // 子类，覆写父类方法
    class Sub extends Base {

        @Override
        void fun(int price, int[] discounts) {
            System.out.println("Sub......fun");
        }
    }
}
```
结果：编译通不过。

注意：覆写的方法参数与父类相同，不仅仅是类型、数量，还包括显示形式。

# 建议7：小心自增的陷阱
```
package com.company;

/**
 * 警惕自增的陷阱
 */
public class Client {
    public static void main(String[] args) {
        int count = 0;
        for (int i = 0; i < 10; i++) {
            count = count++;
        }
        System.out.println("count=" + count);
    }
}
```
count++是一个表达式，是有返回值的，它的返回值就是count自加前的值，Java对自加是这样处理的：首先把count的值（注意是值，不是引用）拷贝到一个临时变量区，然后对count变量加1，最后返回临时变量区的值。
程序第一次循环时的详细处理步骤如下：
* 步骤1 JVM把count值（其值是0）拷贝到临时变量区。
* 步骤2 count值加1，这时候count的值是1。
* 步骤3 返回临时变量区的值，注意这个值是0，没修改过。
* 步骤4 返回值赋值给count，此时count值被重置为0。

"count=count++" 这条语句可以按照如下代码来解释：
```
    public static int mockAdd(int count) {
        //先保存初始值
        int temp = count;
        //做自增操作
        count = count + 1;
        //返回原始值
        return temp;
    }
```
