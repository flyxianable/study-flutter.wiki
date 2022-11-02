
一、示例

        Center(
            child: Container(

              color: Colors.grey,

              child: Transform(

                alignment: Alignment.topRight, //相对于坐标系原点的对齐方式

                transform: Matrix4.skewY(0.3), ////沿Y轴倾斜0.3弧度

                child: Container(

                  padding: EdgeInsets.all(8),

                  color: Colors.orange,

                  child: Text(

                    "hello, world!",

                    style: TextStyle(color: Colors.white, fontSize: 28),

                  ),
                ),
              ),
            ),
          ),

【效果】

![image](https://user-images.githubusercontent.com/2321886/199423399-cd59c2d7-904f-45b3-900c-fd9a29fa41a6.png)
