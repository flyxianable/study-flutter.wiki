**参考：https://blog.csdn.net/weixin_45365889/article/details/102570765**

编写登录页面和接口请求 www.wanandroid.com 网站

**代码见lib/common下的Wanandroid**

## 一、登录页面

class LoginRoute extends StatefulWidget {

  @override
  State<StatefulWidget> createState() {
    // TODO: implement createState

    return new _LoginState();

  }
}

class _LoginState extends State<LoginRoute> {

  TextEditingController nameController = new TextEditingController();

  TextEditingController pwdController = new TextEditingController();

  @override
  Widget build(BuildContext context) {

    return MaterialApp(

      home: Scaffold(

        appBar: AppBar(

          title: Text("login page"),

        ),
        body: Padding(

          padding: const EdgeInsets.all(20),

          child: Column(

            children: [

              TextField(

                autofocus: true,

                decoration: InputDecoration(

                  labelText: "用户名",

                  hintText: "注册时填写的用户名或邮箱",

                  prefixIcon: Icon(Icons.person),

                ),

                controller: nameController,

              ),
              TextField(

                autofocus: true,

                decoration: InputDecoration(

                  labelText: "密码",

                  hintText: "登录密码",

                  prefixIcon: Icon(Icons.person),

                ),

                controller: pwdController,

                obscureText: true,
              ),
              Padding(

                padding: const EdgeInsets.only(top: 50),

                child: ElevatedButton(

                  onPressed: () {

                    onLogin();

                  },

                  child: Text("登录"),
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }

  void onLogin() async{

    //编写登录请求方法后添加
     
  }
}

## 二、编写登录请求方法

class Wanandroid{

  Future login(String userName, String pwd) async{

    Dio dio = Dio();

    dio.options..baseUrl = 'https://www.wanandroid.com/';

    // 添加拦截器
    dio.interceptors

      ..add(LogInterceptor(

        requestHeader: true,

        requestBody: true,

        responseHeader: true,

        responseBody: true,

      ));

    // 发起请求
    Response response = await dio.post('user/login',

        data: FormData.fromMap({

          "username": userName,

          "password": pwd,

        }));

   //待运行打印出json数据，自动转换实体类

  }

}

## 三、运行，控制台输出json

flutter: {"data":{"admin":false,"chapterTops":[],"coinCount":10,"collectIds":

[],"email":"","icon":"","id":142588,"nickname":"flyxianable","password":"","publicName":"flyxianable","token":"","type":0,

"username":"flyxianable"},"errorCode":0,"errorMsg":""}


## 四、使用网站生成dart实体类

https://app.quicktype.io/

json复制到左边的 “1” 区， 可以在“1”区 给你的实体类起个名字， dart代码会在中间的 “2”区自动生成，然后使用右边 “3” 区的 copy复制就可以了。

![image](https://user-images.githubusercontent.com/2321886/201826751-4a97ed45-7994-466b-bdae-c2516d1dacde.png)


## 五、使用网站生成的代码创建实体类

**没有初始化的需要加 符号 ？处理一下**

import 'dart:convert';

WanUser wanUserFromJson(String str) => WanUser.fromJson(json.decode(str));

String wanUserToJson(WanUser data) => json.encode(data.toJson());

class WanUser {

  //省略

}

## 六、使用实体类解析json

**在Wanandroid的请求之后补充解析代码，并修改返回类型**

WanUser user = WanUser.fromJson(response.data);

**完整代码如下：**

class Wanandroid{

  Future<WanUser> login(String userName, String pwd) async{
    Dio dio = Dio();

    dio.options..baseUrl = 'https://www.wanandroid.com/';

    // 添加拦截器
    dio.interceptors
      ..add(LogInterceptor(
        requestHeader: true,
        requestBody: true,
        responseHeader: true,
        responseBody: true,
      ));

    // 发起请求
    Response response = await dio.post('user/login',
        data: FormData.fromMap({
          "username": userName,
          "password": pwd,
        }));

  
    WanUser user = WanUser.fromJson(response.data);
    return user;

  }

}

## 七、补充onLogin方法代码

  void onLogin() async{

     WanUser user = await Wanandroid().login(nameController.text, pwdController.text);

     if(user != null && user.data != null){

       print("user = " + user.data!.nickname.toString());

     }
  }





