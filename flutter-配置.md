
# 一、环境配置注意事项

## 1、环境变量更新

当环境变量设置好之后，每次重启电脑，需要在命令行执行来更新环境变量：source $HOME/.bash_profile

## 2、打开xcode方法

安装xcode后，打开iOS模拟器的指令：open -a Simulator

## 3、打开iOS模拟器失败的处理方法：

错误提示：Unable to boot  simulator

**【 删除xcode缓存 】**

(1) Go to [About this Mac > Storage > Manage > Developer]

(2) Delete all the content (no worries!)

## 3、flutter运行报错的处理

**错误提示：**

Error: Cannot run with sound null safety, because the following dependencies
    don't support null safety:

     - package:dio
     - package:http_parser

**解决方式：使用安全模式运行**

flutter run --no-sound-null-safety

