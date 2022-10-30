参考：https://book.flutterchina.club/chapter1/dart.html#_1-4-4-%E5%BC%82%E6%AD%A5%E6%94%AF%E6%8C%81

# 【第三章：future】

## 一、Future异步用法

 ##   1、delayed，then, catchError, whenComplete，都是链式调用，返回的还是Future对象
  
   #### a、Future.delayed 创建了一个延时任务
  ####  b、then中接收异步结果
  ####  c、catchError中捕获错误
   #### d、whenComplete无论异步任务执行成功或失败都会回调的方法

  int currentTimeMillis() {

    return new DateTime.now().millisecondsSinceEpoch;

  }

  void doFutureDelay(){

    int begin = currentTimeMillis();

    Future.delayed(Duration(seconds: 2), (){

      return "doFuture";

    }).then((data){

      int space  = currentTimeMillis() - begin;

      print(data + "; overed time =  " + space.toString());

    }).catchError((e) =>{

      print("e =" + e.toString())

    }).whenComplete(() => {

      //不管成功或失败，都要执行的

    }
    );
  }

   ## 2、wait用法

  ####  等待多个异步任务都执行结束，才会执行的方法
  ####  使用场景：多个异步并发，但需要所有并发结果都回来之后才能继续执行的场景
   
  void doFutureWait(){
    var result;

    Future.wait([Future.delayed(Duration(seconds: 2), (){

      return "wait 1";

    }), Future.delayed(Duration(seconds: 2), (){

      return "wait 2";

    })]).then((value) => {

      result = value[0] + " & " +  value[1],

      print(result)

    });
  }