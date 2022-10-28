Welcome to the flutter-study wiki!

# 【Dart语言学习】

参考：https://book.flutterchina.club/chapter1/dart.html

## 一、变量声明

### 1. var

类似于 JavaScript 中的var，它可以接收任何类型的变量，但**最大的不同是 Dart 中 var 变量一旦赋值，类型便会确定，则不能再改变其类型**，如

var t = "hi world";

**// 下面代码在dart中会报错，因为变量t的类型已经确定为String，**

**// 类型一旦确定后则不能再更改其类型。**

**t = 1000;**

### 2、dynamic和Object

**(1) 相同点**

Object 是 Dart 所有对象的根基类，也就是说在 **Dart 中所有类型都是Object的子类(包括Function和Null)**，所以任何类型的数据都可以赋值给Object声明的对象。

dynamic与Object声明的变量都可以赋值任意对象，且后期可以改变赋值的类型，这和 var 是不同的，如：

dynamic t;

Object x;

t = "hi world";

x = 'Hello Object';

//下面代码没有问题

t = 1000;

x = 1000;

**（2）不同点**

**dynamic 与Object 的最大的区别是在静态类型检查上**：

使用 Object 时，我们只是在说接受任意类型，我们需要的是一个 Object。类型系统会保证其类型安全。

dynamic 则是告诉编译器，我们知道自己在做什么，不用做类型检测

  dynamic dyn;
  Object obj;

  void testDynaObj(){

    dyn.abc();
    obj.abc(); //编译报错

    String a = dyn.str;
    String b = obj.str; //编译报错
  }



# 【第一个statefulWidget工程】

