###  参考：https://juejin.cn/post/6844903874617147399

###  代码示例：PubDemo.dart

# app生命周期

## 一、添加监听步骤；

 ### 1、state类 使用with 继承 mixin类WidgetsBindingObserver

 with的用法见之前的dart学习第二部分《函数和mixin》https://github.com/flyxianable/study-dart/wiki
 dart用mixin定义可以被多继承的类。

 class PubState extends State<PubRandomPage> with WidgetsBindingObserver


 ###  2、在initState方法添加监听

  @override
  void initState() {

    super.initState();

    //app监听生命周期
    WidgetsBinding.instance.addObserver(this);

  }

  ### 3、在dispose里移除监听
  
  @override
  void dispose() {

    super.dispose();

    WidgetsBinding.instance.removeObserver(this);

  }

   ### 4、State类重写父类didChangeAppLifecycleState方法

     @override

     void didChangeAppLifecycleState(AppLifecycleState state) {

    super.didChangeAppLifecycleState(state);

    if(state == AppLifecycleState.paused){

    }else if(state == AppLifecycleState.resumed){

    }

