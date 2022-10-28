Welcome to the flutter-study wiki!

# 【Dart语言学习】

参考：https://book.flutterchina.club/chapter1/dart.html

目录：
1、变量：https://github.com/flyxianable/flutter-study/wiki#%E4%B8%80%E5%8F%98%E9%87%8F%E5%A3%B0%E6%98%8E
2、函数：
3、future


## 一、变量声明

### 1. var

类似于 JavaScript 中的var，它可以接收任何类型的变量，但**最大的不同是 Dart 中 var 变量一旦赋值，类型便会确定，则不能再改变其类型**，如

var t = "hi world"; ✅

**// 下面代码在dart中会报错，因为变量t的类型已经确定为String，**

**// 类型一旦确定后则不能再更改其类型。**

**t = 1000;** ❌


### 2、dynamic和Object

**(1) 相同点**

Object 是 Dart 所有对象的根基类，也就是说在 **Dart 中所有类型都是Object的子类(包括Function和Null)**，所以任何类型的数据都可以赋值给Object声明的对象。

dynamic与Object声明的变量都可以赋值任意对象，且后期可以改变赋值的类型，这和 var 是不同的，如：

dynamic t;

Object x;

t = "hi world";  ✅

x = 'Hello Object'; ✅

//下面代码没有问题

t = 1000;  ✅

x = 1000;  ✅

**（2）不同点**

**dynamic 与 Object 的最大的区别是在静态类型检查上**：

使用 Object 时，我们只是在说接受任意类型，我们需要的是一个 Object。类型系统会保证其类型安全。

dynamic 则是告诉编译器，我们知道自己在做什么，不用做类型检测

  **示例：**

class DartTest{

  //测试dynamic和Object
  dynamic dyn;
  Object obj;

  void testDynaObj(){

    //方法

    dyn.abc(); ✅
    编译不报错，因为dynamic不做编译检查

    obj.abc(); ❌
    编译报错，因为Object没有abc()这个方法

    //属性
    String a = dyn.str;  ✅
    编译不报错，因为dynamic不做编译检查

    String b = obj.str; ❌
    编译报错，因为Object没有str这个属性

  }

}


### 3、final和const

   相同点：都是常量的写法 

   不同点：const比final更加严格。
          final只是要求变量在初始化后值不变，但通过final，我们无法在编译时（运行之前）知道这个变量的值；
          而const所修饰的是编译时常量，我们在编译时就已经知道了它的值，显然，它的值也是不可改变的。

   **示例：**

  class DartTest{

 
  //测试final 和const

  final finalA;  ❌

  //错误，没有赋值

  final finalB = "abc";
  
  const constA = "A"; ❌

  //在类内部的const必须定位为static，估计一般不这么用

  //Only static fields can be declared as const.

  // (Documentation)  Try declaring the field as final, or adding the keyword 'static'.

  
  const constE = constB; ✅  //赋值

}

  const constB = "B"; ✅
  const constC = "C"; ✅
  const constD = constB; ✅

  //正确，定义在class外面，就不用声明为静态了


### 4、空检查

  testA() {

    int i;  ✅

    print(i * 8); ❌

   //The non-nullable local variable 'i' must be assigned before it can be used. (Documentation)

    // Try giving it an initializer expression, or ensure that it's assigned on every execution path.

  }

  testB(){

    int i = 8; ✅//默认为不可空，必须在定义时初始化。

    int? j; ✅// 定义为可空类型，对于可空变量，我们在使用前必须判空。

    // 如果我们预期变量不能为空，但在定义时不能确定其初始值，则可以加上late关键字，
    // 表示会稍后初始化，但是在正式使用它之前必须得保证初始化过了，否则会报错

    late int k; ✅

    int a = k * 5; ❌

    //The late local variable 'k' is definitely unassigned at this point. (Documentation)
    //Ensure that it is assigned on necessary execution paths.

    k=9; ✅

    int b = k * 5; 对勾

  }


### 5、函数

Dart是一种真正的面向对象的语言，所以即使是函数也是对象，并且有一个类型Function。
这意味着函数可以赋值给变量或作为参数传递给其他函数，这是函数式编程的典型特征。

class FunctionTest{
  
  void say(String str){
    String my = str;
    print("function say");
  }

  void test(){
    var say = ("abc");
    print(say);
  }
}

执行new FunctionTest().test()的结果：

**I/flutter: abc**

通过打印结果可以知道，函数并没有被调用，只是被赋值了，代码逻辑也确实如此。



