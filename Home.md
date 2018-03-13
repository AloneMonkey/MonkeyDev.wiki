### Welcome to the MonkeyDev wiki!

This is a Tool for Jailbreak and Non-jailbreak developer.

If you have a jailbreak device, you can use it to write a `CaptainHook Tweak`、`Logos Tweak` or `Command-line Tool`。

![](http://7xtdl4.com1.z0.glb.clouddn.com/WX20170713-180349.png)

If you don't have a jailbreak device, you can create a `MonkeyApp` project to debug and hook 
third-party application.

![](http://7xtdl4.com1.z0.glb.clouddn.com/WX20170713-180657.png)

let's start!!!

这是一个为越狱和非越狱开发人员准备的工具，主要包括四个模块:

### Logos Tweak
使用[theos](https://github.com/theos/theos/wiki/Installation)提供的`logify.pl`工具将`*.xm`文件转成`*.mm`文件进行编译，集成了`CydiaSubstrate`，可以使用`MSHookMessageEx`和`MSHookFunction`来`Hook` OC函数和指定地址。

### CaptainHook Tweak
使用[CaptainHook](https://github.com/rpetrich/CaptainHook/)提供的头文件进行OC 函数的Hook以及属性的获取。

### Command-line Tool
可以直接创建运行于越狱设备的命令行工具

### MonkeyApp
这是自动给第三方应用集成Reveal、Cycript和注入dylib的模块，支持调试dylib和第三方应用，支持Pod给第三放应用集成SDK，只需要准备一个砸壳后的ipa或者app文件即可。

# 中文
* [安装](https://github.com/AloneMonkey/MonkeyDev/wiki/%E5%AE%89%E8%A3%85)
* [开始使用](https://github.com/AloneMonkey/MonkeyDev/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8)
* [配置说明](https://github.com/AloneMonkey/MonkeyDev/wiki/%E9%85%8D%E7%BD%AE%E8%AF%B4%E6%98%8E)
* [非越狱App集成](https://github.com/AloneMonkey/MonkeyDev/wiki/%E9%9D%9E%E8%B6%8A%E7%8B%B1App%E9%9B%86%E6%88%90)
* [CocoaPods](https://github.com/AloneMonkey/MonkeyDev/wiki/CocoaPods)
* [非越狱插件Pod](https://github.com/AloneMonkey/MonkeyDev/wiki/%E9%9D%9E%E8%B6%8A%E7%8B%B1%E6%8F%92%E4%BB%B6Pod)
* [更新日志](https://github.com/AloneMonkey/MonkeyDev/wiki/%E6%9B%B4%E6%96%B0%E6%97%A5%E5%BF%97)

# 英文

* [Installation](https://github.com/AloneMonkey/MonkeyDev/wiki/Installation)
* [Quick start](https://github.com/AloneMonkey/MonkeyDev/wiki/Quick-start)
* [Custom Settings](https://github.com/AloneMonkey/MonkeyDev/wiki/Custom-Settings)