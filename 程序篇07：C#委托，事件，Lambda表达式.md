### 网上讲的不错的贴子，浅显易懂
#### C#委托介绍：

<https://www.cnblogs.com/tommy-huang/p/4828589.html>

<https://blog.csdn.net/qq_37310110/article/details/85629006>

#### C#事件介绍：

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
del myDelegate=x=>{return x*x;};
int j = myDelegate(5); //j=25
```
=> 运算符具有与赋值运算符 (=) 相同的优先级，并且是右结合运算符。

#### 使用lambda表达式实现委托：

<https://www.cnblogs.com/gdpw/p/9221469.html>