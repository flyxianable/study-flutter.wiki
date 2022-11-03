SingleChildScrollView 多个子项内容相似或者具有共性时，可以使用listview替换，代码更少，更简洁了。

见 scrollToListview.dart

           ListView.builder(
                itemCount: fits.length,
                itemBuilder: (BuildContext context, int index) {
              return buildImageFit(index);
            }),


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