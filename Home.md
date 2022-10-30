Welcome to the study-flutter wiki!

## 一、Widget

   #### 参考：https://book.flutterchina.club/chapter2/

   ### 1、StatelessWidget

       用于不需要维护状态的场景，它通常在build方法中通过嵌套其他 widget 来构建UI，在构建过程中会递归的构建其嵌套的 widget 

   ### 2、StatelessWidget
       
       （1）类定义

        abstract class StatefulWidget extends Widget {

        const StatefulWidget({ Key key }) : super(key: key);
    
        @override
        StatefulElement createElement() => StatefulElement(this);
    
        @protected
        State createState();
}
       


一、flutter生命周期


