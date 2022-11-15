**参考：https://blog.csdn.net/weixin_45365889/article/details/102570765**

**代码见lib/common下的Wanandroid**

## 一、登录页面

import 'package:flutter/material.dart';
import 'package:github_flutter_client/common/wanLogin.dart';
import 'package:github_flutter_client/models/WanUser.dart';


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
    // TODO: implement build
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

flutter: {"data":{"admin":false,"chapterTops":[],"coinCount":10,"collectIds":[],"email":"","icon":"","id":142588,"nickname":"flyxianable","password":"","publicName":"flyxianable","token":"","type":0,"username":"flyxianable"},"errorCode":0,"errorMsg":""}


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

  WanUser({
    this.data,

    this.errorCode = 0,

    this.errorMsg,

  });

  Data? data;

  int errorCode;

  String? errorMsg;

  factory WanUser.fromJson(Map<String, dynamic> json) => WanUser(

    data: Data.fromJson(json["data"]),

    errorCode: json["errorCode"],

    errorMsg: json["errorMsg"],
  );

  Map<String, dynamic> toJson() => {

    "data": data!.toJson(),

    "errorCode": errorCode,

    "errorMsg": errorMsg,
  };
}

class Data {

  Data({
    this.admin = false,

    this.chapterTops,

    this.coinCount = 0,

    this.collectIds,

    this.email,

    this.icon,

    this.id = 0,

    this.nickname,

    this.password,

    this.publicName,

    this.token,

    this.type = 0,

    this.username,
  });

  bool admin;
  List<dynamic>? chapterTops;

  int coinCount;

  List<dynamic>? collectIds;

  String? email;

  String? icon;

  int id;

  String? nickname;

  String? password;

  String? publicName;

  String? token;

  int type;

  String? username;

  factory Data.fromJson(Map<String, dynamic> json) => Data(

    admin: json["admin"],

    chapterTops: List<dynamic>.from(json["chapterTops"].map((x) => x)),

    coinCount: json["coinCount"],

    collectIds: List<dynamic>.from(json["collectIds"].map((x) => x)),

    email: json["email"],
    icon: json["icon"],
    id: json["id"],
    nickname: json["nickname"],
    password: json["password"],
    publicName: json["publicName"],
    token: json["token"],
    type: json["type"],
    username: json["username"],
  );

  Map<String, dynamic> toJson() => {

    "admin": admin,
    "chapterTops": List<dynamic>.from(chapterTops!.map((x) => x)),
    "coinCount": coinCount,
    "collectIds": List<dynamic>.from(collectIds!.map((x) => x)),
    "email": email,
    "icon": icon,
    "id": id,
    "nickname": nickname,
    "password": password,
    "publicName": publicName,
    "token": token,
    "type": type,
    "username": username,
  };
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



