### Linq查询类似sql数据库的查询方式，对集合类型（泛型列表）进行数据查询。
#### 操作三部曲：①取数据源 ②创建查询 ③执行查询
语言集成查询 (LINQ) 不仅可用于检索数据，而且还是一个功能强大的数据转换工具。通过使用 LINQ 查询，您可以将源序列用作输入，并采用多种方式修改它以创建新的输出序列。您可以通过排序和分组来修改该序列，而不必修改元素本身。但是，LINQ 查询的最强大的功能是能够创建新类型。这一功能在 select 子句中实现。 

Kongfu类：
```
namespace _013_LINQ
{
    class Kongfu {
        public int Id { get; set; }
        public string Name { get; set; }
        public int Power { get; set; }
        public override string ToString()
        {
            return string.Format("Id: {0}, Name: {1}, Power: {2}", Id, Name, Power);
        }
    }
}
```
MartialArtsMaster类：
```
namespace _013_LINQ {
    /// <summary>
    /// 武林高手
    /// </summary>
    class MartialArtsMaster {
        public int Id { get; set; }
        public string Name { get; set; }
        public int Age { get; set; }
        public string Menpai { get; set; }
        public string Kongfu { get; set; }
        public int Level { get; set; }

        public override string ToString()
        {
            return string.Format("Id: {0}, Name: {1}, Age: {2}, Menpai: {3}, Kongfu: {4}, Level: {5}", Id, Name, Age, Menpai, Kongfu, Level);
        }
    }
}
```
Linq查询：
```
using System;
using System.Collections.Generic;

namespace _013_LINQ
{
    internal class Program
    {
        private static void Main(string[] args)
        {
            //初始化武林高手
            var masterList = new List<MartialArtsMaster>()
            {
                new MartialArtsMaster() {Id = 1, Name = "黄蓉", Age = 18, Menpai = "丐帮", Kongfu = "打狗棒法", Level = 9},
                new MartialArtsMaster() {Id = 2, Name = "洪七公", Age = 70, Menpai = "丐帮", Kongfu = "打狗棒法", Level = 10},
                new MartialArtsMaster() {Id = 3, Name = "郭靖", Age = 22, Menpai = "丐帮", Kongfu = "降龙十八掌", Level = 10},
                new MartialArtsMaster() {Id = 4, Name = "任我行", Age = 50, Menpai = "明教", Kongfu = "葵花宝典", Level = 1},
                new MartialArtsMaster() {Id = 5, Name = "东方不败", Age = 35, Menpai = "明教", Kongfu = "葵花宝典", Level = 10},
                new MartialArtsMaster() {Id = 6, Name = "林平之", Age = 23, Menpai = "华山", Kongfu = "葵花宝典", Level = 7},
                new MartialArtsMaster() {Id = 7, Name = "岳不群", Age = 50, Menpai = "华山", Kongfu = "葵花宝典", Level = 8},
                new MartialArtsMaster() {Id = 8, Name = "令狐冲", Age = 23, Menpai = "华山", Kongfu = "独孤九剑", Level = 10},
                new MartialArtsMaster() {Id = 9, Name = "梅超风", Age = 23, Menpai = "桃花岛", Kongfu = "九阴真经", Level = 8},
                new MartialArtsMaster() {Id = 10, Name = "黄药师", Age = 23, Menpai = "梅花岛", Kongfu = "弹指神通", Level = 10},
                new MartialArtsMaster() {Id = 11, Name = "风清扬", Age = 23, Menpai = "华山", Kongfu = "独孤九剑", Level = 10}
            };
            //初始化武学
            var kongfuList = new List<Kongfu>()
            {
                new Kongfu() {Id = 1, Name = "打狗棒法", Power = 90},
                new Kongfu() {Id = 2, Name = "降龙十八掌", Power = 95},
                new Kongfu() {Id = 3, Name = "葵花宝典", Power = 100},
                new Kongfu() {Id = 4, Name = "独孤九剑", Power = 100},
                new Kongfu() {Id = 5, Name = "九阴真经", Power = 100},
                new Kongfu() {Id = 6, Name = "弹指神通", Power = 100}
            };

            //1、查询所有武学级别大于8的武林高手
            //使用LINQ做查询(表达式写法)

            var res = from m in masterList
                          //from后面设置查询的集合
                      where m.Level > 8
                          //where后面跟上查询的条件
                      select m.Name;
                          //表示m的结果结合返回

            //执行查询
            foreach (var temp in res)
            {
                Console.WriteLine(temp);
            }

        }
    }
}
```

```
            //2、Linq联合查找
            //取得所学功夫杀伤力大于90的武林高手
            var res = from m in masterList
                      from k in kongfuList
                      where m.Kongfu==k.Name&&k.Power>90
                      select m;
            foreach(var i in res)
            {
                Console.WriteLine(i);
            }
```
```
            //3、对查询结果进行排序
            var res = from m in masterList
                      where m.Level > 8 && m.Menpai == "丐帮"
                      //orderby m.Age //正向排序
                      //根据符合要求的年龄进行反向排序
                      orderby m.Age descending
                      select m;
            foreach(var i in res)
            {
                Console.WriteLine(i);
            }
```
```
            //4、量词操作符any all判断集合中是否满足某个条件
            //集合中所有都满足才返回true
            bool res1 = masterList.All(m => m.Menpai == "丐帮");
            //集合中只要有一个满足就返回true
            bool res2 = masterList.Any(m => m.Menpai == "丐帮"); 
            //可以用来判断列表中是否有某个属性为特定值的元素，很实用！！！
            Console.WriteLine(res1);//false
            Console.WriteLine(res2);//true

```
