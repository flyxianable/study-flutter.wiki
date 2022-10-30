Welcome to the study-flutter wiki!

     参考：https://book.flutterchina.club/chapter2/
          https://juejin.cn/post/6844903874617147399

   ## 一、StatelessWidget

       用于不需要维护状态的场景，它通常在build方法中通过嵌套其他 widget 来构建UI，在构建过程中会递归的构建其嵌套的 widget 

   ## 二、StatefulWidget
       
       1、类定义

        abstract class StatefulWidget extends Widget {

        const StatefulWidget({ Key key }) : super(key: key);
    
        @override
        StatefulElement createElement() => StatefulElement(this);
    
        @protected
        State createState();
        }
        
        2、createState() 

        用于创建和 StatefulWidget 相关的状态，它在StatefulWidget的生命周期中可能会被多次调用。

        3、State

        一个 StatefulWidget 类会对应一个 State 类，State表示与其对应的 StatefulWidget 要维护的状态。
        
        4、State生命周期
      
        ![state生命周期](https://raw.githubusercontent.com/flyxianable/study-flutter/main/state%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F.jpg)

       ## 三、路由

       见工程代码示例

      //跳转页面
      Navigator.push(

      context,

      MaterialPageRoute(builder: (context) => Echo(text: "hi, Echo text", background: Colors.red)),

    );

