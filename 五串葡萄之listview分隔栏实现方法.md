## listview分隔符实现方法

### 一、在item组件里自行添加

【示例】

         ListView.builder(
                itemCount: fits.length,
                itemBuilder: (BuildContext context, int index) {
              return
                Column(
                  children: [
                    buildImageFit(index),
                    buildDivider(),
                  ],
                );
                buildImageFit(index);
            })



### 二、使用listview.separated组件

       ListView.separated(
          itemCount: fits.length,
          itemBuilder: (BuildContext context, int index) {
            return buildImageFit(index);
          },
          separatorBuilder: (BuildContext context, int index) {
            return buildDivider();
          },
        )

【两种方式都可以实现，看你习惯哪种了，代码量其实差不多】

**【封装的item构建方法】**
var fits = [BoxFit.contain, BoxFit.cover, BoxFit.fill, BoxFit.fitWidth, BoxFit.fitHeight];

Widget buildImageFit(int index) {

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
              fit: fits[index],
            ),
            Padding(
              padding: const EdgeInsets.only(left: 40),

              child: Text(fits[index].name),
            ),
          ],
        ),
      ],
    ),
  );
}

Widget buildDivider() {

  return Divider(

    height: 2.0,

    color: Colors.red,
  );
}
