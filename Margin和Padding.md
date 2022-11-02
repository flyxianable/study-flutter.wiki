## 一、Margin和Padding的区别

   Margin：间距在组件外部
   Padding：间距在组件内部

   类似android布局中中layout_margin和padding属性。

## 二、示例

### 1、Margin示例

   Container(

          color: Colors.grey,

          child: Container(

            height: 50,

            margin: const EdgeInsets.all(30),

            color: Colors.blue,

            alignment: Alignment.center,

            child: Text("hi you gary"),

            // ),
          ),
        )

**【效果】**

![image](https://user-images.githubusercontent.com/2321886/199394542-afbf2919-e5e7-41ce-adb9-cfc142c98916.png)
