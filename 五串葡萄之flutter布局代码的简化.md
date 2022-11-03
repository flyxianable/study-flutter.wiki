### 简化心得：将可以抽成Widget的尽量抽出来。
### 用图片fit的示例来进行说明

### 一、未简化的代码 

**见ImageComplexDemo.dart**

SingleChildScrollView(
         
          child: Column(

            children: [

              Padding(
                padding: const EdgeInsets.all(20),
                child: Column(
                  children: [
                    Row(
                      children: [
                        Image.asset(
                          "assets/images/putao.jpeg",
                          width: 200,
                          height: 200,
                          fit: BoxFit.contain,
                        ),
                        Padding(
                          padding: const EdgeInsets.only(left: 40),
                          child: Text("contain"),
                        ),
                      ],
                    ),
                  ],
                ),
              ),

              Divider(
                height: 2.0,
                color: Colors.red,
              ),

              Padding(
                padding: const EdgeInsets.all(20),
                child: Column(
                  children: [
                    Row(
                      children: [
                        Image.asset(
                          "assets/images/putao.jpeg",
                          width: 200,
                          height: 200,
                          fit: BoxFit.cover,
                        ),
                        Padding(
                          padding: const EdgeInsets.only(left: 40),
                          child: Text("cover"),
                        ),
                      ],
                    ),
                  ],
                ),
              ),

              Divider(
                height: 2.0,
                color: Colors.red,
              ),

              Padding(
                padding: const EdgeInsets.all(20),
                child: Column(
                  children: [
                    Row(
                      children: [
                        Image.asset(
                          "assets/images/putao.jpeg",
                          width: 200,
                          height: 200,
                          fit: BoxFit.fill,
                        ),
                        Padding(
                          padding: const EdgeInsets.only(left: 40),
                          child: Text("fill"),
                        ),
                      ],
                    ),
                  ],
                ),
              ),

              Divider(
                height: 2.0,
                color: Colors.red,
              ),

              Padding(

                padding: const EdgeInsets.all(20),
                child: Column(
                  children: [
                    Row(
                      children: [
                        Image.asset(
                          "assets/images/putao.jpeg",
                          width: 200,
                          height: 200,
                          fit: BoxFit.fitWidth,
                        ),
                        Padding(
                          padding: const EdgeInsets.only(left: 40),
                          child: Text("fitWidth"),
                        ),
                      ],
                    ),
                  ],
                ),
              ),

              Divider(

                height: 2.0,
                color: Colors.red,
              ),

              Padding(

                padding: const EdgeInsets.all(20),
                child: Column(
                  children: [
                    Row(
                      children: [
                        Image.asset(
                          "assets/images/putao.jpeg",
                          width: 200,
                          height: 200,
                          fit: BoxFit.fitHeight,
                        ),
                        Padding(
                          padding: const EdgeInsets.only(left: 40),
                          child: Text("fitHeight"),
                        ),
                      ],
                    ),
                  ],
                ),
              ),

              Divider(
                height: 2.0,
                color: Colors.red,
              ),
            ],
          ),
          // ),
        ),

**【❗️布局代码非常冗余，看起来头大】**

### 二、布局代码简化

 ####   1、分析：

     发现滚动控件里面就是5个Image和5个分隔符而已，图片都一样，只是fit填充方式和文字展示不同而已

  ####  2、找到相似点，抽取方法。

   flutter所有的组件都是Widget，所以返回值是Widget就可以，因为fit不同，我们把fit当作参数传过来就好了，我们中间的实现部分将之前的复制过来，改改就可以了。很简单吧。

     Widget buildImageFit(BoxFit boxFit) {

    return Padding(

      padding: const EdgeInsets.all(20),

      child: Column(

        children: [
          Row(
            children: [
              Image.asset(
                "assets/images/putao.jpeg",
                width: 200,
                height: 200,
                fit: boxFit,
              ),
              Padding(
                padding: const EdgeInsets.only(left: 40),
                child: Text(boxFit.name),
              ),
            ],
          ),
        ],
      ),
    );
  }

【divide 分割栏， 封装不封装都可以】
  Widget buildDivider(){
    return Divider(
      height: 2.0,
      color: Colors.red,
    );
  }


**【简化后的代码，非常整洁】**

SingleChildScrollView(

          child: Column(

            children: [

              buildImageFit(BoxFit.contain),

              buildDivider(),

              buildImageFit(BoxFit.cover),

              buildDivider(),

              buildImageFit(BoxFit.fill),

              buildDivider(),

              buildImageFit(BoxFit.fitWidth),

              buildDivider(),

              buildImageFit(BoxFit.fitHeight),

            ],
          ),
          // ),
        ),
   
**【注；item相似也可以用listview实现，下节我们来试试】**
见https://github.com/flyxianable/study-flutter/wiki/%E7%94%A8listview%E6%9B%BF%E6%8D%A2SingleChildScrollView

展示效果跟image fit那一章节一样

【效果】

![image](https://user-images.githubusercontent.com/2321886/199645802-c2021f28-4abe-46d5-8df9-b8a0be99e33a.png)
![image](https://user-images.githubusercontent.com/2321886/199645896-d8847f8e-6514-4e48-b8b3-2d0ac8b31ecf.png)

