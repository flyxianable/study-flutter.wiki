
## 流布局简单来说就是自动折航，按照从左到右，从上到下的顺序

### 一、参数说明

spacing：主轴方向子widget的间距

runSpacing：纵轴方向的间距

alignment：横轴方向对齐方式

runAlignment：纵轴方向的对齐方式

### 二、示例

**见wrapDemo.dart**

      Wrap(
          spacing: 4,

          runSpacing: 10,

          alignment: WrapAlignment.center,

          children: [

            Chip(label: Text("descriptionA"), avatar: CircleAvatar(backgroundColor: Colors.red, child: Text("A")),),

            Chip(label: Text("descriptionB"), avatar: CircleAvatar(backgroundColor: Colors.blue, child: Text("B"))),

            Chip(label: Text("descriptionC"), avatar: CircleAvatar(backgroundColor: Colors.yellow, child: Text("C"))),

            Chip(label: Text("descriptionD"),  avatar: CircleAvatar(backgroundColor: Colors.green, child: Text("D"))),

          ],
        ),

**【效果】**

![image](https://user-images.githubusercontent.com/2321886/199391524-f75187ec-dcfd-4894-9f3e-5af89b1f27ed.png)
