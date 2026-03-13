---
date: 2026-03-02
tags:
  - 语言
---

### 函数内联inline
```
在java中匿名内部类调用时会自动产生一个字节码文件，格式为类名+$+1.class，
这个为临时文件是动态生成的，而相同的lambda表达式就不会生成这个文件，但是会生成对象实例。
而在kotlin中lambda表达式虽然也不会生成字节码文件，但是依旧有对象实例，这是可以通过内联优化
```
### 闭包
```
匿名函数能访问自身作用域之外的属性，例如kotlin中的lambda表达式
```
### init初始化块
```
主构造函数无法编写函数体，可以用init初始化块代替
kotlin初始化块在类被实例化的时候执行，静态代码块在类被加载进内存的时候执行
```
### initlate
```
initlate只能给引用类型使用，不能给基本数据类型使用
```
### 构造函数
```
次构造函数中必须调用主构造函数
次构造函数里面不能像主构造函数那样定义属性
```
### 运算符重载operator
``` kotlin
class Student(var name: String, var age: Int) {
    operator fun plus(another: Student): Student {
        return Student(this.name + another.name, this.age + another.age)
    }
}
```
### 中缀函数infix
```
1.必须是成员函数
2.只有一个参数
3.参数不能有默认值
```
### 解构声明
```
class Student(var name: String, var age: Int) {
    operator fun component1() = name   // 使用 component1
    operator fun component2() = age    // 使用 component2
}
```
### 访问权限
```
在类中定义成员属性时，不同可见性的访问权限如下：
• private 意味着该成员仅在此类中可见（包括其所有成员）
• protected 与 private 的可见性类似，外部无法使用，但在子类中可以使用
• internal 意味着本项目中任何地方都会看到其 internal 成员，但是别人引用我们项目时不行。
• public 意味着任何地方都可以访问。
```
### 官方扩展函数
```
apply,类用this表示，可以this连续调用方法，并返回this
let，类用it表示，返回自定义值
run，类用this表示，其余和let一样
also，
takeif，判断，成功返回it，不成功返回null
with
```
### 协变，逆变，抗变
```
协变(Covariance): 向上转换，子类向父类转换，使用out关键字
逆变(Contravariance): 向下转换，父类向子类转换，使用in关键字
抗变(Invariant): 无法互相转换
```
### 可变长参数
```
一个函数中可变长参数只能有一个，可变长参数类型表示的数组需要用*号解构
```
### 数据类 Data
```
数据类声明后，编译器会根据主构造函数中声明的所有属性自动为其生成以下函数： 
• .equals() / .hashCode()
• .toString() 生成的字符串格式类似于 "User(name=John, age=42)" 
• .componentN() 与按声明顺序自动生成用于解构的函数 
• .copy() 用于对对象进行拷贝
```
### 匿名类 object
```
1.直接修饰类可以声明该类为单例
2.在表达式中修饰类，并重写函数，可以用作匿名内部类
3.使用object companion修饰内部类可以声明为伴生类，伴生类可以使用外部类的属性
```
## 委托模式
```
两个类实现同一个抽象接口，可以使用by关键字，让一个类的所有逻辑委托给同级别的另一个类实现

by lazy{}
将属性用by lazy修饰，在获取属性值的时候就会调用lazy{}里面的逻辑。lazy本质上是一个委托类，将属性委托给lazy
```
### 把属性委托给Delegates.observable观察值变化
```
var p: String by Delegates.observable("我是初始值") {
    prop, old, new ->
    println("检测到$prop 的值发生变化，旧值：$old -> 新值：$new")
}
```
### 讲一个属性委托给另一个属性
```
var p: String by ::a
```
### 密封类
```
使用sealed修饰类，不能挎包访问，本身是抽象的
```