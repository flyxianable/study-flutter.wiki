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

### 2、Padding示例

     Center(
          child:
          Container(
            padding: const EdgeInsets.all(40),
            color: Colors.blue,
            child:
            Text("hi you boy"),
          ),
        )

【效果】

![image](https://user-images.githubusercontent.com/2321886/199395751-00861b9c-7b8a-47e9-b37f-5ddff5089185.png)



