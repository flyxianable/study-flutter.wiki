一、Image fit的几种样式

1、BoxFit.fill:充满父容器

2、BoxFit.contain:尽可能大，保持图片分辨率

3、BoxFit.cover:充满容器，可能会被截断。

4、BoxFit.fitWidth:图片填满宽度，高度可能会被截断

5、BoxFit.fitHeight:图片填满高度，宽度可能会被截断

编写一个demo，来看一下各种样式的区别

SingleChildScrollView(

          // child: Padding(

          //   padding: const EdgeInsets.all(20),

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
      ),
    );
  }

  /**
   * 抽出来一个方法
   */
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

  Widget buildDivider(){
    return Divider(
      height: 2.0,
      color: Colors.red,
    );
  }

【效果】

![image](https://user-images.githubusercontent.com/2321886/199645802-c2021f28-4abe-46d5-8df9-b8a0be99e33a.png)
![image](https://user-images.githubusercontent.com/2321886/199645896-d8847f8e-6514-4e48-b8b3-2d0ac8b31ecf.png)
