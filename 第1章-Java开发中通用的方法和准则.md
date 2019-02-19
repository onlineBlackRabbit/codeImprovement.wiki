# 建议1：不要在常量和变量中出现易混淆的字母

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

# 建议8：不要让旧语法困扰你
```
package com.company;

/**
 * 不用让旧语法困扰你
 */
public class Client {

    public static void main(String[] args) {
        //数据定义及初始化
        int fee = 200;
        //其他业务处理
        saveDefault:
        save(fee);
        //其他业务处理
    }

    static void saveDefault() {
    }

    static void save(int fee) {
    }
}
```
注意：goto语法。

# 建议9：少用静态导入
从java5开始引入了静态导入语法，目的是为了减少字符输入量，提高代码的可阅读性。
```
package com.company.section1;

/**
 * 建议9：少用静态导入
 */
public class MathUtils {
    //计算圆面积
    public static double calCircleArea(double r) {
        return Math.PI * r * r;
    }

    //计算球面积
    public static double calBallArea(double r) {
        return 4 * Math.PI * r * r;
    }
}
```
使用静态导入后的程序如下：
```
package com.company.section2;

import static java.lang.Math.PI;

;

/**
 * 静态导入
 */
public class MathUtils {
    //计算圆面积
    public static double calCircleArea(double r) {
        return PI * r * r;
    }

    //计算球面积
    public static double calBallArea(double r) {
        return 4 * PI * r * r;
    }
}
```
静态导入的作用是把Math类中的PI常量引入到本类中。

如果在一个类中有多个静态导入语句时，若还使用了*通配符，简直是恶梦，看一段例子：
```
package com.company.section3;

import java.text.NumberFormat;

import static java.lang.Double.parseDouble;
import static java.lang.Integer.parseInt;
import static java.lang.Math.PI;
import static java.text.NumberFormat.getInstance;

public class Client {
    //输入半径和精度要求，计算面积
    public static void main(String[] args) {
        double s = PI * parseDouble(args[0]);
        NumberFormat nf = getInstance();
        nf.setMaximumFractionDigits(parseInt(args[1]));
        formatMessage(nf.format(s));
    }

    //格式化消息输出
    public static void formatMessage(String s) {
        System.out.println("圆面积是：" + s);
    }
}
```
对于静态导入，一定要遵循两个规则：
* 不使用*通配符，除非是导入静态常量类（只包含常量的类或接口）。
* 方法名是具有明确、清晰表象意义的工具类。

来看看JUnit4中使用的静态导入的例子：
```
package com.company.section3;

import org.junit.Test;

import static org.junit.Assert.*;

/*
 * 具有明确表象意义的方法
 */
public class DaoTest {
    @Test
    public void testInsert() {
        //断言
        assertEquals("foo", "foo");
        assertFalse(Boolean.FALSE);
    }
}

class Base {
    public Object doSomething(String str) {
        return null;
    }
}

class Sub extends Base {
    @Override
    public String doSomething(String str) {
        return null;
    }
}
```

# 建议10：不要在本类中覆盖静态导入的变量和方法
```
package com.company;

/**
 * 建议10：不用在本类中覆盖静态导入的变量和方法
 */
public class Client {

    //常量名与静态导入的PI相同
    public final static String PI = "祖冲之";

    //方法名与静态导入的相同
    public static int abs(int abs) {
        return 0;
    }

    public static void main(String[] args) {
        System.out.println("PI=" + PI);
        System.out.println("abs(100)=" + abs(-100));
    }
}
```
结果：
PI=祖冲之
abs(100)=0

注意： 编译器“最短路径”原则：如果能够在本类中查找到的变量、常量、方法，就不会到其他包或父类、接口中查找，以确保本类中的属性、方法优先。因此，如果要变更一个被静态导入的方法，最好的办法是在原始类中重构，而不是在本类中覆盖。

# 建议11：养成良好习惯，显示声明UID
来看一个简单的序列化类：
```
package com.company;

import java.io.Serializable;

public class Person implements Serializable {

    private static final long serialVersionUID = 3424643650528555799L;

    private String name;
    private int age;


    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        this.age = age;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    protected void test() {

    }

}
```
定义一个消息的生产者，代码如下：
```
package com.company;

/**
 * 消息的生产者，也就是序列化类
 */
public class Producer {
    public static void main(String[] args) throws Exception {
        Person person = new Person();
        person.setName("混世魔王");
        //序列化，保存到磁盘上
        SerializationUtils.writeObject(person);
    }
}
```
引入一个工具类，作用是对一个类进行序列化和反序列化，并存储到硬盘上（模拟网络传输），其代码如下：
```
package com.company;

import java.io.*;

/**
 * 序列化工具
 */
public class SerializationUtils {
    private static String FILE_NAME = "c:/obj.bin";

    // 序列化
    public static void writeObject(Serializable s) {
        try {
            ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream(FILE_NAME));
            oos.writeObject(s);
            oos.close();
        } catch (Exception e) {
            //异常处理
        }
    }

    public static Object readObject() {
        Object obj = null;
        // 反序列化化
        try {
            ObjectInput input = new ObjectInputStream(new FileInputStream(FILE_NAME));
            obj = input.readObject();
            input.close();
        } catch (Exception e) {
            //异常处理
        }
        return obj;
    }

}
```
发送到消费者，并进行反序列化，生成实例对象，代码如下：
```
package com.company;

/**
 * 养成良好习惯，显式声明UID
 */

public class Consumer {

    public static void main(String[] args) throws Exception {
        // 反序列化化
        Person p = (Person) SerializationUtils.readObject();
        System.out.println("name=" + p.getName());
    }
}
```

JVM是根据什么来判断一个类版本的呢？
通过SerialVersionUID，也叫流标识符（Stream Unique Identifier），既类的版本定义的，可以显示声明也可以隐世声明。显示声明格式如下：
```
private static final long serialVersionUID = 3424643650528555799L;
```
生成的依据是通过包名、类名、继承关系、非私有的方法和属性，以及参数、返回值等诸多因子计算得出的，极度复杂，基本上计算出来的这个值是唯一的。

注意：显示声明serialVersionUID可以避免对象不一致，但尽量不要以这种方式向JVM“撒谎”。

# 建议12：避免用序列化类在构造函数中为不变量赋值
序列化的规则：如果final属性是一个直接量，在反序列化时就会重新计算。
反序列化规则：反序列化时构造函数不会执行。
```
package com.company;

import java.io.Serializable;

public class Person implements Serializable{	
	private static final long serialVersionUID = 91282334L;
	//不变量初始不赋值
	public  final String name;
	//构造函数为不变量赋值
	public Person(){
		name="德天使";
	}
}

package com.company;

import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.ObjectInput;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.io.Serializable;

/**
 * 序列化工具
 */
public class SerializationUtils {
	private static String FILE_NAME = "c:/obj.bin";

	// 序列化
	public static void writeObject(Serializable s) {
		try {
			ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream(FILE_NAME));
			oos.writeObject(s);
			oos.close();
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
	
	public static Object readObject(){
		Object obj=null;
		// 反序列化化
		try {
			ObjectInput input = new ObjectInputStream(new FileInputStream(FILE_NAME));
			obj = input.readObject();
			input.close();
		} catch (Exception e) {
			e.printStackTrace();
		}
		return obj;
	}

}

package com.company;

public class Serialize {
	public static void main(String[] args) {
		//序列化以作持久保存
		SerializationUtils.writeObject(new Person());
	}
}

package com.company;

/**
 * 
 * 序列化类避免在构造函数中为不变量赋值
 *
 */
public class Deserialize {
	public static void main(String[] args) {
		//反序列化
		Person p = (Person)SerializationUtils.readObject();
		
		System.out.println(p.name);
	}
}
```
注意：在序列化类中，不使用构造函数为final变量赋值。

# 建议13：避免为final变量复杂赋值
为final变量赋值还有一种方式：通过方法赋值，即直接在声明时通过方法返回值赋值。
```
package com.company;

import java.io.Serializable;

public class Person implements Serializable{	
	private static final long serialVersionUID = 91282334L;
	//通过方法返回值为final变量赋值
	public  final String name=initName();	
	//初始化方法名
	public String initName(){
		return "德天使";
	}
}
```
保存到磁盘上（或网络传输）的对象文件包括两部分：
（1）类描述信息
包括包路径、继承关系、访问权限、变量描述、方法签名、返回值，以及变量的关联类信息。要注意的一点时，它并不是class文件的翻版，它不记录方法、构造函数、static变量等的具体实现。之所以类描述会被保存，很简单，时因为能去也能回嘛，这保证反序列化的健壮运行。
（2）非瞬态（transient关键字）和非静态（static关键字）的实例变量值
注意，这里的值如果时一个基本类型，好说，就是一个简单值保存下来；如果时复杂对象，也简单，连该对象和关联类信息一起保存，并且持续递归下去（关联类也必须实现Serializable接口，否则会出现序列化异常），也就是说递归到最后，其实还是基本数据类型的保存。

总结，反序列化时final变量在以下情况下不会被重新赋值：
* 通过构造函数为final变量赋值
* 通过方法返回值为final变量赋值
* final修饰的属性不是基本类型

# 建议14：使用反序列化类的私有方法巧妙解决部分属性持久化问题
序列化独有机制：序列化回调。
Java调用ObjectOutputStream类把一个对象转换成流数据时，会通过反射检查被序列化的类是否有writeObject方法，并且检查其是否符合私有、无返回值的特性。若有，则会委托该方法进行对象序列化，若没有，则由ObjectOutputStream按照默认规则继续序列化。同样，在从流数据恢复成实例对象时，也会检查是否有一个私有的readObject方法，如果有，则会通过该方法读取属性值。此处有几个关键但要说明：
（1）out.defaultWriteObject()
告知JVM按照默认的规则写入对象，惯例的写法是写在第一句里。
（2）in.defaultReadObject()
告知JVM按照默认规则读入对象，惯例的写法也是写在第一句里。
（3）out.writeXX和in.readXX
分别是写入和读出相应的值，类似一个队列，先进先出，如果此处有复杂的数据逻辑，建议按封装Collection对象处理。
```
package com.company.section2;

import java.io.IOException;
import java.io.Serializable;

public class Person implements Serializable{
	private static final long serialVersionUID =60407L;
	//姓名
	private String name;
	//薪水
	private transient Salary salary;
	
	public Person(String _name,Salary _salary){
		name=_name;
		salary=_salary;
	}
	
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
	public Salary getSalary() {
		return salary;
	}
	public void setSalary(Salary salary) {
		this.salary = salary;
	}
	
	//序列化时的handler
	private void writeObject(java.io.ObjectOutputStream out) throws IOException {
		out.defaultWriteObject();
		out.writeInt(salary.getBasePay());
	}
	//反序列化时的hanlder
	private void readObject(java.io.ObjectInputStream in) throws IOException,ClassNotFoundException {
		in.defaultReadObject();
		salary = new Salary(in.readInt(),0);
	}
	
	
}
```

# 建议15：break万万不可忘

# 建议16：易变业务使用脚本语言编写
```
package com.company;

import java.io.FileReader;
import java.util.Scanner;

import javax.script.Bindings;
import javax.script.Invocable;
import javax.script.ScriptContext;
import javax.script.ScriptEngine;
import javax.script.ScriptEngineManager;
/**
 * 
 * 使用内置的脚本语言
 *
 */
public class Client {
	public static void main(String[] args) throws Exception {		
		//获得一个javascript的执行引擎
		ScriptEngine engine=new ScriptEngineManager().getEngineByName("javascript");
		//建立上下文变量
		Bindings bind=engine.createBindings();
		bind.put("factor", 1);
		//绑定上下文，作用域是当前引擎范围 
		engine.setBindings(bind,ScriptContext.ENGINE_SCOPE);
		Scanner input = new Scanner(System.in);
		while(input.hasNextInt()){
			int first = input.nextInt();
			int sec = input.nextInt();
			System.out.println("输入参数是："+first+","+sec);
			//执行js代码
			engine.eval(new FileReader("c:/model.js"));
			//是否可调用方法
			if(engine instanceof Invocable){	
				Invocable in=(Invocable)engine;
				//执行js中的函数
				Double result = (Double)in.invokeFunction("formula",first,sec);
				System.out.println("运算结果："+result.intValue());
			}
		}	
	}
}

function formula(var1,var2){
    return var1 + var2 - factor;
}
```

# 建议17：慎用动态编译
```
package com.company;

import java.io.IOException;
import java.lang.reflect.Method;
import java.net.URI;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

import javax.tools.JavaCompiler;
import javax.tools.JavaFileObject;
import javax.tools.SimpleJavaFileObject;
import javax.tools.StandardJavaFileManager;
import javax.tools.ToolProvider;

/**
 * 
 * 慎用动态编译
 *
 */

public class Client {
	public static void main(String[] args) throws Exception {
		//Java源代码
		String sourceStr = "public class Hello{	public String sayHello(String name){return \"Hello,\" + name + \"!\";}}";
		//类名及文件名
		String clsName = "Hello";
		//方法名
		String methodName = "sayHello";
		//当前编译器
		JavaCompiler cmp = ToolProvider.getSystemJavaCompiler();
		//Java标准文件管理器
		StandardJavaFileManager fm = cmp.getStandardFileManager(null,null,null);
		//Java文件对象
		JavaFileObject jfo = new StringJFO(clsName,sourceStr);
		//编译参数，类似与javac <options>中的options
		List<String> optionsList = new ArrayList<String>();
		//编译文件的存放地方，注意：此处是为Eclipse工具特设的
		optionsList.addAll(Arrays.asList("-d","./bin"));
		//要编译的单元
		List<JavaFileObject> jfos = Arrays.asList(jfo);
		//设置编译环境
		JavaCompiler.CompilationTask task = cmp.getTask(null, fm, null, optionsList,null,jfos);		
		//编译成功
		if(task.call()){
			//生成对象
			Object obj = Class.forName(clsName).newInstance();
			Class<? extends Object> cls = obj.getClass();
			//调用sayHello方法
			Method m = cls.getMethod(methodName, String.class);
			String str = (String) m.invoke(obj, "Dynamic Compilation");
			System.out.println(str);
		}
	}
}

//文本中的Java对象
class StringJFO extends SimpleJavaFileObject{
	//源代码
	private String content = "";
	//遵循Java规范的类名及文件
	public StringJFO(String _javaFileName,String _content){
		super(_createStringJavaObjectUri(_javaFileName),Kind.SOURCE);
		content = _content;
	}
	
	//产生一个uri资源路径
	private static URI _createStringJavaObjectUri(String name){
		//注意此处没有设置包名
		return URI.create("String:///" + name + Kind.SOURCE.extension);
	}
	
	//文本文件代码
	@Override
	public CharSequence getCharContent(boolean ignoreEncodingErrors)
			throws IOException {
		return content;
	}	
}
```
在使用动态编译时，需要注意以下几点：
（1）在框架中谨慎使用
（2）不要在要求高性能的项目中使用
（3）动态编译要考虑安全问题
（4）记录动态编译过程

# 建议18：避免instanceof非预期结果
instanceof操作符的左右操作数必须有继承或实现关系，否则编译会失败。
```
package com.company;

import java.util.Date;

/**
 * 避免instanceof非预期结果
 */
@SuppressWarnings("all")
public class Client {	
	public static void main(String[] args) {
		//String对象是否是Object的实例
		boolean b1 = "Sting" instanceof Object;
		//String对象是否是String的实例
		boolean b2 = new String() instanceof String;
		//Object对象是否是String的实例
		boolean b3 = new Object() instanceof String;
		//拆箱类型是否是装箱类型的实例
	//	boolean b4 = 'A' instanceof Character;
		//空对象是否是String的实例
		boolean b5 = null instanceof String;
		//类型转换后的空对象是否是String的实例
		boolean b6 = (String)null instanceof String;
		//Date对象是否是String的实例
	//	boolean b7 = new Date() instanceof String;
		//在泛型类中判断String对象是否是Date的实例
		boolean b8 = new GenericClass<String>().isDateInstance("");
		

	}
}

class GenericClass<T>{
	//判断是否是Date类型
	public boolean isDateInstance(T t){
		return t instanceof Date;
	}
}

```

# 建议19：断言绝对不是鸡肋
在什么情况下使用assert呢？一句话：按照正常执行逻辑不可能到达的代码区域可以放置assert。具体分为三种情况：
（1）在私有方法中放置assert作为输入参数的校验
（2）流程控制中不可能达到的区域
（3）建立程序探针
```
package com.company.section3;


public class Client {
	
	public static void main(String[] args) {
		
	}
	
	public void doSomething(){
		int i = 7;
		while(i >7){
			/*业务处理*/
		}
		assert false:"到达这里就表示错误";
	}
	
}
```

# 建议20：不要只替换一个类
注意：发布应用系统时禁止使用类文件替换方式，整体WAR包发布才是完全之策。