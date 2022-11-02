
参考：https://book.flutterchina.club/chapter6/single_child_scrollview.html#_6-2-2-%E5%AE%9E%E4%BE%8B

示例： 见代码SingScrollDemo.dart

        Scrollbar(

          child: SingleChildScrollView(

            child: Padding(

                padding: EdgeInsets.all(40),

                child: Center(

                  child: Column(

                    children:

                        str .split("")
     
                        .map((e) => Padding(
             
                                    padding: EdgeInsets.only(bottom: 10),

                                   child: Text(e)),
                        ).toList(),
                  ),
                )),
          ),

