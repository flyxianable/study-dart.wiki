# 【第三章：函数及mixin】

## 一、函数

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


## 二、mixin含义：

Dart 是不支持多继承的，但是它支持 mixin，简单来讲 mixin 可以 “组合” 多个类。

## 1、示例：

## 2、说明：

定义一个 Person 类，实现吃饭、说话、走路和写代码功能，同时定义一个 Dog 类，实现吃饭、和走路功能：

人类和狗子都有的行为上走路和吃饭，所以单独抽象出来，类似面向对象的接口；
但人类和狗子走路的方式不同，人是2条腿走路，狗子是4条腿走路，在类实现时进行重写。

后面引申出IT男和渣男，主要用于活跃气氛哈。

## 3、代码

/**
 * 人之所以区别于猿猴，是因为学会了发明工具
 */

class Person{

  say(){

    print("say something, balabala");

  }

  makeTools(){

    print("makeTools make person become different with the monkey");

  }
}

/**
 * 往面向对象靠，这有点像接口interface

 */
mixin Eat{

  eat(){

    print("eat, eat, just eat, like a pig to eat ha");

  }
}

/**
 * 行走

 */

mixin Walk{

  walk(){

    print("walk with legs, two or four, three? who ha");

  }

}

/**
 * 编码

 */

mixin Code{

  code(){

    print("coding, coding and coding, no stop, so pitful, ha");

  }
}

/**
 * 渣

 */

mixin Bad{

  bad(){

    print("is so bad！");

  }

}

/**
 * 狗子用4条腿走路

 */

class Monkey with Walk, Eat{

  @override
  walk() {

    // TODO: implement walk
   print("walk with four legs");

  }

}

/**
 * 瘸腿狗子用3条腿走路

 */

class LameDog extends Dog{

  walk() {

    // TODO: implement walk

    print("walk with three legs");
  }
}

/**
 * 男人
 */

class Man extends Person with Walk, Eat{

  @override
  walk() {

    print("walk with two legs");

  }

  male(){

    print("is  male");
  }

}

/**
 * 渣男，首先是个男人，然后很渣
 */

class BadMan extends Man with Bad{
}

/**
 * IT男首先是个人，然后会走，会吃，会写代码。不会写代码最多算个男人
 */

class ITMan extends Person with Walk, Eat, Code{

}

/**
 * IT渣男，比如xx哈
 */

class ItBadMan extends BadMan{
  
}
  
