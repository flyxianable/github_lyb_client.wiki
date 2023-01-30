Welcome to the gsy_github_lyb_demo wiki!

#【项目介绍】

参考：https://juejin.cn/post/6844903652340039693

**对照https://github.com/CarGuo/gsy_github_app_flutter 编写github 的项目，主要包含以下功能：**

1、欢迎页

welcome.dart

2、登录

login_page.dart

3、webview页面

login_web_page.dart

4、列表

5、我的

# 【开发笔记】

## 一、调试技巧

【新工程运行步骤】

flutter pub get

flutter run

**【修改代码后热重载hot reload】**

https://flutter.cn/docs/development/tools/hot-reload

直接在android studio命令行输入 r 就可以。

## 二、页面loading

### 1、EasyLoading用法

**【介绍】**

全局的单例loading，在app入口的MaterialApp的builder中初始化一次后，就可以随意使用了。

因为是单例，所以不用担心loading状态不一致的情况了。

**【使用方法】**

见https://pub.dev/packages/flutter_easyloading

**注：最新版本和使用方法均以pub官方库为准**

### 2、flutter_spinkit

https://pub.dev/packages/flutter_spinkit
https://blog.51cto.com/jianguo/4916198

**各种样式的loading，本项目中使用SpinKitDoubleBounce**

**【示例】**

  Row(

      mainAxisAlignment: MainAxisAlignment.center,

      children: [

        SpinKitDoubleBounce(color: Theme.of(context).primaryColor),

        Text(

          "loading",

          style: TextStyle(color: Colors.black, fontSize: 16),

        ),
      ],
    )



## 二、Fluttertoast

https://pub.dev/packages/fluttertoast

Fluttertoast.showToast(
        msg: "This is Center Short Toast",
        toastLength: Toast.LENGTH_SHORT,
        gravity: ToastGravity.CENTER,
        timeInSecForIosWeb: 1,
        backgroundColor: Colors.red,
        textColor: Colors.white,
        fontSize: 16.0
    );


## 三、TextField输入框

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
)

## 四、背景动画simple_animations

官方文档：https://pub.dev/packages/simple_animations

三方文章：https://ducafecat.tech/2022/01/21/2022/create-an-animation-screen-in-flutter/

**动画制作工具（有bug）**

https://felixblaschke.github.io/liquid-studio/#/

到处后有时候展示不对，而且用最新的5.0.0，代码中部分类已找不到，暂用3.1.1，存在版本过低和展示不正确的bug。

## 五、webview

https://pub.dev/packages/webview_flutter

### 1、示例

 import 'dart:io';

 import 'package:webview_flutter/webview_flutter.dart';

 class WebViewExample extends StatefulWidget {

   @override
   WebViewExampleState createState() => WebViewExampleState();
 }

 class WebViewExampleState extends State<WebViewExample> {

   @override
   void initState() {

     super.initState();

     // Enable virtual display. 安卓启动虚拟展示

     if (Platform.isAndroid) WebView.platform = AndroidWebView();
   }

   @override
   Widget build(BuildContext context) {

     return WebView(

       initialUrl: 'https://flutter.dev',

     );
   }
 }

### 2、url拦截

**navigationDelegate**

**【示例】**

         WebView(

            initialUrl: "https://xx",

            navigationDelegate: (NavigationRequest request) {

              if (request.url.startsWith("xxxx")) {
               
                return NavigationDecision.prevent;

              }

              return NavigationDecision.navigate;
            },
            
          )

### 3、web页面加载完毕

**onPageFinished**

**【示例】**

       WebView(

            initialUrl: "https://xx",
            
            onPageFinished: (String str) {

              //页面加载结束的操作，比如关闭laoding等

            },
          )

## 六、github auth注册

见https://github.com/CarGuo/gsy_github_app_flutter第3步和第4步

**【转】**

### 3、重点 （申请client id和secret）

你需要自己在lib/common/config/目录下 创建一个ignoreConfig.dart文件，然后输入你申请的Github client_id 和 client_secret。
 class NetConfig {
   static const CLIENT_ID = "xxxx";
 
   static const CLIENT_SECRET = "xxxxxxxxxxx";
 }

  [注册 Github APP 传送门](https://github.com/settings/applications/new)，当然，前提是你现有一个github账号(～￣▽￣)～ 。

### 4、callback URL

如果使用安全登录（授权登录），那么在上述注册 Github App 的 Authorization callback URL 一栏必须填入 gsygithubapp://authed

![image](https://user-images.githubusercontent.com/2321886/202692709-1c260799-9295-4996-96dc-2514178febad.png)

## 七、通过webview请求授权code

### 1、url

https://github.com/login/oauth/authorize?client_id=${NetConfig.CLIENT_ID}

         &state=app&

        scope=user,repo,gist,notifications,read:org,workflow&

        redirect_uri=gsygithubapp://authed

CLIENT_ID就是注册获取到的id

### 2、拦截

拦截以“gsygithubapp://authed”开头的url，并从中获取code


## 八、通过授权code请求登录接口

**见git_login_dio.dart**

**【github api】**

https://docs.github.com/cn/developers/apps/building-oauth-apps/authorizing-oauth-apps

_默认情况下，响应采用以下形式：_

_access_token=gho_16C7e42F292c6912E7710c838347Ae178B4a&scope=repo%2Cgist&token_type=bearer_

_如果在 Accept 标头中提供格式，则还可以接收不同格式的响应。 例如 Accept: application/json 或 Accept: application/xml：_

_Accept: application/json_

_{_

  _"access_token":"gho_16C7e42F292c6912E7710c838347Ae178B4a",_

  _"scope":"repo,gist",_

  _"token_type":"bearer"_

_}_

**注意：但设置后还是返回text格式，使用Uri获取参数的方式解析；**

## 八、json转dart实体类
https://app.quicktype.io/

## 九、阿里素材库

阿里巴巴矢量库https://www.iconfont.cn/

https://www.cnblogs.com/zhouyong0330/p/14304394.html

1、加购物车

2、进入我的购物车，下载代码

3、将解压后的文件导入工程

4、在工程中引用

fonts:
     
    - family: aliIconFont  //fontFamily的命名，随意

      fonts:
        - asset: static/font/iconfont.ttf //与下载的文件一致

5、创建icon

图标编码在iconfont.css里面找

class GitStyle{

  static const String FONT_FAMILY = 'aliIconFont';
  
  static const IconData MAIN_DYNIMIC =
  const IconData(0xe672, fontFamily: FONT_FAMILY);

}

## 十、圆角矩形

参考：https://juejin.cn/post/6844903812264640519

## 十一、listview的下拉刷新，上拉加载更多


### 【第一种方式：RefreshIndicator+ScrollController】
参考：
https://juejin.cn/post/6992513095956430862

https://www.jianshu.com/p/c945aa1ac0cc

下拉刷新：RefreshIndicator

上拉加载更多：ScrollController

**示例：见dynamic_refreshindicator_page.dart**

      RefreshIndicator(

            onRefresh: () async {

            },

            child: ListView.builder(

              controller: scrollController,
            ),

          )

  void initState() {

    super.initState();
   
    scrollController.addListener(scrollListener);

  }

  scrollListener() {

    if (scrollController.position.pixels ==

        scrollController.position.maxScrollExtent) {

      print('滑动到了最底部');
     
    }
  }

### 【第二种方式：pull_to_refresh】

https://pub.dev/packages/pull_to_refresh

https://juejin.cn/post/6990276828329934861

**示例：见dynamic_smart_refresh_page.dart**

     SmartRefresher(

            enablePullDown: true,

            enablePullUp: haveNextPage,

            header: WaterDropHeader(),

            footer: CustomFooter(

            ),

            controller: _refreshController,

            onRefresh: () {
              
            },

            onLoading: () {
             
            },

            child: ListView.builder(

            ),
          ),
        ),

## 十二、tab导航栏

### 1、顶部tab导航栏

【参考】https://flutter.cn/docs/cookbook/design/tabs

       https://blog.csdn.net/u014005316/article/details/104210516

【示例代码】见home_page.dart

DefaultTabController(

      length: 3,

      child: Scaffold(

        appBar: AppBar(

          title: Text("github home"),

          bottom: TabBar(

            tabs: [

              _renderTab(GitStyle.MAIN_DYNIMIC, "home_dynamic"),

              _renderTab(GitStyle.MAIN_TREND, "home_trend"),

              _renderTab(GitStyle.MAIN_MY, "home_my"),
            ],
          ),
        ),
        body: TabBarView(

          children: [

            DynamicSmartRefreshPage("动态"),

            DynamicRefreshIndicatorPage("趋势"),

            DynamicRefreshIndicatorPage("我的"),

          ],

        ),
      ),
    )

### 2、底部导航栏

BottomNavigationBar + PageView组合实现

BottomNavigationBar只有点击的效果，滑动需要使用PageView来联动


参考：官方：https://api.flutter.dev/flutter/material/BottomNavigationBar-class.html

https://developer.aliyun.com/article/863681

代码见home_bottom_tab_page.dart

     Scaffold(

        body: PageView(

          children: widgets,

          controller: _pageController,

          onPageChanged: (index){

            setState(() {

              selectIdx = index;

            });
          },

        ),

        bottomNavigationBar: BottomNavigationBar(

          currentIndex: selectIdx,

          items: [

            _renderBarItem(GitStyle.MAIN_DYNIMIC, "home_dynamic"),

            _renderBarItem(GitStyle.MAIN_TREND, "home_trend"),

            _renderBarItem(GitStyle.MAIN_MY, "home_my"),

          ],
          onTap: (int index) {

            _pageController.jumpToPage(index);

            setState(() {

              selectIdx = index;

            });
          },
        
        ),
      );








