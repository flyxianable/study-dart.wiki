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

Object 是 Dart 所有对象的根基类，也就是说在 **Dart 中所有类型都是Object的子类(包括Function和Null)**，所以任何类型的数据都可以赋值给Object声明的对象。

dynamic与Object声明的变量都可以赋值任意对象，且后期可以改变赋值的类型，这和 var 是不同的，如：

dynamic t;

Object x;

t = "hi world";

x = 'Hello Object';

//下面代码没有问题

t = 1000;

x = 1000;


# 【第一个statefulWidget工程】

