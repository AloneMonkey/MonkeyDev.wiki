## 准备好砸壳的ipa或者app

第一步是准备好砸壳的ipa或者app，可以从第三方应用市场或者[iphonecake](http://www.iphonecake.com)去下一个。

## 创建MonkeyApp项目

点击`File - New - Project...`创建iOS项目，选择`MonkeyApp`。

![](http://7xtdl4.com1.z0.glb.clouddn.com/script_1499873384414.png)

创建完成之后，你会得到一个这样的工程:

![](http://7xtdl4.com1.z0.glb.clouddn.com/script_1499873471085.png)

这里我创建的项目名字就是`MonkeyApp`，所以下面对应的都是`MonkeyApp`，你自己创建的由你的项目名字而定!

`MonkeyAppDylib`这个是将被注入目标App的动态库，你自己要hook的代码可以在`MonkeyAppDylib.m`文件里面写，我在里面写了一些Demo代码，支持OC runtime的HOOK，C函数的fishhook。

`AntiAntiDebug`这个里面是反反调试的代码。

`fishhook`这个是自动集成的fishhook模块。

下面Framewroks已经自动集成了`Reveal.framework`和`Cycript.framework`。

## 拖入编译
我准备了一个砸壳了的ipa文件，然后我右键项目里面的TargetApp文件夹Show in Finder，把ipa文件拖入下面的位置(当然app文件夹也可以的):

![](http://7xtdl4.com1.z0.glb.clouddn.com/script_1499874017189.png)

`put ipa or app here`这个文件不要删除。

好了，还要做什么吗？ 不， 不用了。编译运行到非越狱手机。

打开电脑的`Reveal`，就可以看到界面了:

![](http://7xtdl4.com1.z0.glb.clouddn.com/script_1499874140165.png)

`Cycript`查看界面也没有问题:

![](http://7xtdl4.com1.z0.glb.clouddn.com/script_1499874354169.png)

这里Cycript默认端口是`6666`。

# 更多功能

## 动态库调试

在`MonkeyAppDylib.m`文件中写了自己的代码之后就可以直接下断点调试，效果如下:

![](http://7xtdl4.com1.z0.glb.clouddn.com/script_1499876622854.png)

## Demo App

`MonkeyApp`不拖入App或者ipa的情况下，会有一个默认的App，以供读者自己测试，样子大概是这个样子····

对了，运行前，你要把`AntiAntiDebug.m`这个文件的

```
rebind_symbols((struct rebinding[1]){{"sysctl", my_sysctl, (void*)&orig_sysctl}},1);
```

这行代码注释去掉，因为Demo应用有反调试，但是`hooksysctl`这个在某些应用里会导致`_dyld_debugger_notification`这样的崩溃。

em…… Demo就是这个样子:

![](http://7xtdl4.com1.z0.glb.clouddn.com/script_1499874626958.png)

你可以自己修改`MonkeyAppDylib.m`里面的代码，这个是笔者针对`Demo`写的例子啦。。。。

```
CHDeclareClass(CustomViewController)
CHOptimizedMethod(0, self, NSString*, CustomViewController,getMyName){
    //get origin value
    NSString* originName = CHSuper(0, CustomViewController, getMyName);
    
    NSLog(@"origin name is:%@",originName);
    
    //get property
    NSString* password = CHIvar(self,_password,__strong NSString*);
    
    NSLog(@"password is %@",password);
    
    //change the value
    return @"AloneMonkey";
    
}
CHConstructor{
    CHLoadLateClass(CustomViewController);
    CHClassHook(0, CustomViewController, getMyName);
}
```

## 默认集成的库

本工具会默认集成`Reveal.framework`和`Cycript.framework`,em…..

集成的`Reveal.framework`是最新版本的，所以你可能需要最新的`Reveal`，否则使用自己的`Reveal.framework`替换掉`/opt/MonkeyDev/frameworks`下面的`Reveal.framework`。

`Cycript.framework`在`/opt/MonkeyDev/library`目录下面。

可以在如下位置删除掉默认集成的库:

![](http://7xtdl4.com1.z0.glb.clouddn.com/script_1499874870474.png)

## 增加自己的库

emmm。。。。。

动态库的话，把你的`*.framework`文件拷贝到`/opt/MonkeyDev/frameworks`目录下面，然后在下图的位置add进去，emmm。。。。就可以了。

![](http://7xtdl4.com1.z0.glb.clouddn.com/script_1499874870474.png)

静态库的话，直接增加到上面，指定`search path`就可以了，和正常开发没啥区别。。。

不要把静态库拷贝到`/opt/MonkeyDev/frameworks`目录！！！！

Xcode 8需要另外指定一下依赖，选择`Build Phases`，点击`Target Dependencies`增加需要注入的动态库即可。如下:

![](http://7xtdl4.com1.z0.glb.clouddn.com/WX20170713-194938.png)

