给listview列表item指定固定高度，性能会更高，两种方式：itemExtent和prototypeItem

1、知道子项高度，使用itemExtent

2、不知道子项高度，使用prototypeItem，把item的第一个Widget给prototypeItem就可以

【注意】

  1、只有ListView.builder有itemExtent和prototypeItem属性，ListView.separated没有。

  2、itemExtent和prototypeItem不能同时使用，使用其中一个就可以。

【示例】

       ListView.builder(
          itemCount: fits.length,
          // itemExtent: 200,  
          prototypeItem: buildImageFit(0), 
          itemBuilder: (BuildContext context, int index) {
            return buildImageFit(index);
          },
        ),
