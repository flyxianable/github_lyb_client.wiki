Welcome to the gsy_github_lyb_demo wiki!

## 一、项目介绍

**对照https://github.com/CarGuo/gsy_github_app_flutter 编写github 的项目，主要包含以下功能：**

1、欢迎页

welcome.dart

2、登录

login_page.dart

3、webview页面

login_web_page.dart

4、列表

5、我的

## 二、开发笔记

### 1、调试技巧

【新工程运行步骤】

flutter pub get
flutter run

【修改代码后热重载hot reload】

https://flutter.cn/docs/development/tools/hot-reload

直接在android studio命令行输入 r 就可以。


### 2、EasyLoading用法

**【介绍】**

全局的单例loading，在app入口的MaterialApp的builder中初始化一次后，就可以随意使用了。

因为是单例，所以不用担心loading状态不一致的情况了。

**【使用方法】**

见https://pub.dev/packages/flutter_easyloading

**注：最新版本和使用方法均以pub官方库为准**

### 3、TextField输入框

**【使用方法】**

https://book.flutterchina.club/chapter3/input_and_form.html#_3-5-1-textfield

**【示例】**

             TextField(
                  autofocus: true,
                  decoration: InputDecoration(
                    labelText: "密码",
                    hintText: "登录密码",
                    prefixIcon: Icon(Icons.person),
                  ),
                  controller: pwdController,
                  obscureText: true,
                )

**【Flutter 文字与边框(下划线)距离】**

https://blog.csdn.net/qq_31841675/article/details/102783383

TextField(
  decoration: InputDecoration(

    contentPadding: EdgeInsets.only(top: 2.0, bottom: 6.0),//设置文字内容与边框距离

    enabledBorder: UnderlineInputBorder(

        borderSide: BorderSide(

            width: 1,

            color: Color(0xffD5D5D5),

            style: BorderStyle.solid)),
  ),
),

