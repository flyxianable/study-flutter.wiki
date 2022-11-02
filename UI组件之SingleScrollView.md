
参考：https://book.flutterchina.club/chapter6/single_child_scrollview.html#_6-2-2-%E5%AE%9E%E4%BE%8B

示例： 见代码SingScrollDemo.dart

      通过给Column子元素加上padding，然字母超过一屏幕。

        Scrollbar(

          child: SingleChildScrollView(

            child: Padding(

                padding: EdgeInsets.all(40),

                child: Center(

                  child: Column(

                    children:

                        str .split("")
     
                        .map((e) => 

                                    //注释掉padding，则是字母没有间距的效果

                                    //Padding(  
             
                                    //padding: EdgeInsets.only(bottom: 10),

                                   //child: 

                                   Text(e)
     
                                  //),

                        ).toList(),
                  ),
                )),
          ),


 【效果】

  1、没有间距的效果

  
![image](https://user-images.githubusercontent.com/2321886/199465247-6c24087c-b565-4fe5-819c-e6a7cc26246d.png)


 2、有间距的效果 （将注释代码放开就可以了）

![image](https://user-images.githubusercontent.com/2321886/199465632-b78f980e-2ced-4db5-88b7-bd8a65bd4351.png)



