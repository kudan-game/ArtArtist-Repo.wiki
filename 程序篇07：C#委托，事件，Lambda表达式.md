### 网上有很多讲的不错的贴子，浅显易懂
### C#委托介绍：
委托（delegate）是一种存储函数引用的类型。

#### 如果我们要把方法当作参数来传递的化，就要用到委托。简单来说委托是一个类型，这个类型可以赋值一个方法的引用。

委托的定义指定了一个返回类型和一个参数列表。

定义了委托之后，就可以声明该委托类型的变量，接着就可以把一个返回类型、参数列表跟委托一样的函数赋值给这个变量。

#### 委托的使用分两步：1、定义；2、声明（变量）；
```
delegate void IntMethodInvoker(int x);
```
定义了一个委托叫做IntMethodInvoker，这个委托可以指向一个带有int类型，返回值是void的方法。

委托的使用：
```
using System;

namespace _053_委托的使用
{
    //定义一个委托跟函数差不多，区别在于
    //1、定义委托需要加上delegate关键字
    //2、委托的定义不需要函数体
    public delegate double MyDelegate(double param1, double param2);
    class Program
    {
        static double Multiply(double param1, double param2)
        {
            return param1 * param2;
        }

        static double Divide(double param1, double param2)
        {
            return param1 / param2;
        }
        static void Main(string[] args)
        {
            //利用我们定义的委托类型声明了一个新的变量
            MyDelegate de;
            //当我们给一个委托的变量赋值的时候，返回值跟参数列表必须一样，否则无法赋值
            de = Multiply;
            Console.WriteLine(de(2.0, 34.1));
            de = Divide;
            Console.WriteLine(de(2.0, 34.1));
            Console.ReadKey();
        }
    }
}
```
```
GetAString firstStringMethod = new GetAString(x.ToString);
```

只需要把方法名给一个委托的构造方法就可以了。

```
GetAString firstStringMethod = x.ToString;
```

也可以把方法名直接给委托的示例。


#### Action委托
系统提供的内置委托类型，Action委托引用了一个void返回类型的方法，T表示方法参数。
```
namespace _005_Action委托 {
    class Program {
        static void PrintInt(int i)
        {
            Console.WriteLine(i);
        }
        static void PrintString(string str)
        {
            Console.WriteLine(str);
        }
        static void PrintDoubleInt(int i1, int i2)
        {
            Console.WriteLine(i1+i2);
        }
        static void Main(string[] args)
        {
            //定义了一个委托类型，这个类型可以指向一个没有返回值，有一个int参数的方法
            //Action<int> a=PrintInt;
            //定义了一个委托类型，这个类型可以指向一个没有返回值，有一个string参数的方法 在这里系统会自动寻找匹配的方法
            //Action<string> a = PrintString;
            //Action可以后面通过泛型去指定action指向的方法的多个参数的类型 ，参数的类型跟Action后面声明的委托类型是对应着的
            Action<int, int> a = PrintDoubleInt;
            a(34, 23);//57
            Console.ReadKey();
        }
    }
}
```
#### Func委托
Func引用了一个带有一个返回值的方法，它可以传递0或者多到16个参数类型，和一个返回类型
```
Func<out TResult>
Func<in T, out TResult>
Func<in T1, in T2,..., in T16, out TResult>
```
```
using System;

namespace _006_Func委托 {
    class Program {
        static string DoubleInt(int a,int b)
        {
            int res = a + b;
            return res.ToString();
        }
        static void Main(string[] args)
        {
            Func<int, int, string> Plus = DoubleInt;
            string str=Plus(33, 78);
            Console.WriteLine(str);//"111"
            Console.ReadKey();
        }
    }
}
```
<https://www.cnblogs.com/tommy-huang/p/4828589.html>

<https://blog.csdn.net/qq_37310110/article/details/85629006>

### C#事件介绍：
#### 事件（event）基于委托，为委托提供了一个发布/订阅机制，我们可以说事件是一种具有特殊签名的委托。
#### 事件（event）是类或对象向其他类或对象通知发生的事情的一种特殊签名的委托。

事件的声明：
```public event 委托类型 事件名```
事件使用event关键词来声明，他的返回值是一个委托类型。通常事件的命名，以名字+Event 作为他的名称，在编码中尽量使用规范命名，增加代码可以毒性。

观察者模式

Cat类：
```using System;

namespace _012_观察者设计模式_猫捉老鼠
{
    /// <summary>
    /// 猫类
    /// </summary>
    class Cat
    {
        private string name;
        private string color;
        public Cat(string name, string color)
        {
            this.name = name;
            this.color = color;
        }
        /// <summary>
        /// 猫进屋(猫的状态发生改变)（被观察者的状态发生改变）
        /// </summary>
        //public void CatComing(Mouse mouse1,Mouse mouse2,Mouse mouse3)
        public void CatComing()
        {
            Console.WriteLine(color + "的猫" + name + "过来了，喵喵喵 ...");
            //mouse1.RunAway();
            //mouse2.RunAway();
            //mouse3.RunAway();
            if (catCome != null)
                catCome();
        }
        public event Action catCome;//声明一个事件 发布了一个消息
    }
}
```
Mouse类：
```
using System;

namespace _012_观察者设计模式_猫捉老鼠
{
    /// <summary>
    /// 观察者类：老鼠
    /// </summary>
    class Mouse
    {
        private string name;
        private string color;

        public Mouse(string name, string color, Cat cat)
        {
            this.name = name;
            this.color = color;
            cat.catCome += this.RunAway;//把自身的逃跑方法 注册进 猫里面  订阅消息
        }
        /// <summary>
        /// 逃跑功能
        /// </summary>
        public void RunAway()
        {
            Console.WriteLine(color + "的老鼠" + name + "说： 老猫来， 赶紧跑， 我跑， 我使劲跑，我加速使劲跑 ...");
        }
    }
}
```
Main:
```
using System;

namespace _012_观察者设计模式_猫捉老鼠
{
    class Program
    {
        static void Main(string[] args)
        {
            Cat cat = new Cat("加菲猫", "黄色");
            Mouse mouse1 = new Mouse("米奇", "黑色", cat);
            //cat.catCome += mouse1.RunAway;
            //Mouse mouse2 = new Mouse("唐老鸭", "红色",cat);
            //cat.catCome += mouse2.RunAway;
            //Mouse mouse3 = new Mouse("xx", "红色",cat);
            //cat.catCome += mouse3.RunAway;
            Mouse mouse4 = new Mouse("水", "红色", cat);
            //cat.catCome += mouse4.RunAway;
            //cat.CatComing(mouse1,mouse2,mouse3);//猫的状态发生改变
            // 在cat中调用了观察者的方法，当观察者发生改变的时候，需要同时修改被观察者的代码
            cat.CatComing();
            //cat.catCome();//事件不能再类的外部触发，只能在类的内部触发
            Console.ReadKey();
        }
    }
}
```
[[image/console1.JPG]]

网上其他帖子介绍：
<https://www.cnblogs.com/chunhui212/p/5892489.html>

还有一篇也不错：
https://www.cnblogs.com/hehongtao/p/5101824.html

#### Lambda表达式
“Lambda 表达式”(lambda expression)是一个匿名函数，Lambda表达式基于数学中的λ演算得名，直接对应于其中的lambda抽象(lambda abstraction)，是一个匿名函数，即没有函数名的函数。Lambda表达式可以表示闭包（注意和数学传统意义上的不同）。

C#的Lambda 表达式都使用 Lambda 运算符 =>，该运算符读为“goes to”。语法如下：
```
(object argOne, object argTwo) => {; /*Your statement goes here*/}
```
函数体多于一条语句的可用大括号括起。

可以将此表达式分配给委托类型，如下所示：
```
delegate int del(int i);
del myDelegate = (x) => {return x*x;};
int j = myDelegate(5); //j=25
```
=> 运算符具有与赋值运算符 (=) 相同的优先级，并且是右结合运算符。

#### 使用lambda表达式实现委托：

<https://www.cnblogs.com/gdpw/p/9221469.html>