# UI组件 第一章 Flex和Expand

   ### 一、Flex组件

      可以沿着水平或垂直方向排列子组件

      Row和Column都继承自Flex，如果知道方向，可以直接用Row和Column更方便一些。

      Flex本身功能是很强大的，它也可以和Expanded组件配合实现弹性布局。

  ### 二、Expand组件

     Expand只能作为Flex的子组件，他可以按比例拉伸子组件所占的空间。

     因为Row和Column都继承自Flex，所以Expand也可以作为它们的子组件

     ### 【示例】 见flexDemo.dart

     Flex(
          direction: Axis.horizontal,
          children: [
            Expanded(
              child: Container(
                height: 50,
                color: Colors.blue,
              ),
              flex: 2,
            ),
            Expanded(
              child: Container(
                height: 50,
                color: Colors.red,
              ),
              flex: 1,
            ),
          ],
        ),


**【效果】**

![image](https://user-images.githubusercontent.com/2321886/199389483-87b904bd-ba63-40bb-a2ca-32b8b68cebf1.png)

**【tips】**

Flex结合Expand的felx属性使用，这不就是android里的weight属性吗？按权重分配空间的概念。

将Flex换成Row，删除direction属性，效果是一样的。



     