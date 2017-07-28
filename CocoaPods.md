# CocoaPods
MonkeyApp本身是支持CocoaPods集成第三方库的，但是可能有一些设置要修改下。

在MonkeyApp项目，这里假设项目名是`MonkeyPod`,在目录下新建文件`Podfile`写入内容:

```
target 'MonkeyPodDylib' do
     pod 'FLEX'
end
```
这里的Target要设置为动态库而不是App，然后执行`Pod install`。

也可以使用笔者私有CocoaPods:

```
source 'https://github.com/AloneMonkey/MonkeyDevSpecs.git'

target 'MonkeyPodDylib' do
     pod 'FLEX'
     pod 'MonkeyDevPod', '2.0.0'
end
```

# 编译参数修改
1. 如果你拖入的应用同时包含armv7和arm64架构，或者包含的架构和安装设备的架构一致。那么只需要将Target为动态库的`Build Settings`下`Build Active Architecture Only` Debug改成Yes。

2. 如果你拖入的应用砸壳的架构和安装设置架构不一致的话，比如只砸了armv7的架构，但是要安装到64位的机器，就需要把pod进来的所有有源码的库的`Build Settings`下`Build Active Architecture Only` Debug改成No，包括`Pods-xxxxDylib`这个Target。

# 运行效果
<p align="center"><img width="300px" height="600px" src="http://7xtdl4.com1.z0.glb.clouddn.com/script_1500909967471.png"/><p>

# 非越狱插件Pod化
既然支持Pod，当然也支持将自己的插件传到Pod上，然后通过pod安装，简直就是一个非越狱平台的插件商店啊！！！

笔者这里自己弄了一个私有Pod，编辑Podfile：

```
source 'https://github.com/AloneMonkey/MonkeyDevSpecs.git'

target 'MonkeyPodDylib' do
	pod 'MonkeyDevPod'
end
```

然后安装，修改Pods-MonkeyPodDylib的`Build Settings`下`Build Active Architecture Only` Debug改成No。

注释`MonkeyPodDylib.m`文件的:

```
CHConstructor{
    CHLoadLateClass(CustomViewController);
    CHClassHook(0, CustomViewController, getMyName);
}
```

因为`MonkeyDevPod`这个库也是修改屏幕显示的返回字符串为`MonkeyDevPod`，运行即可看到效果。

<p align="center"><img width="300px" height="600px" src="http://7xtdl4.com1.z0.glb.clouddn.com/script_1501002055117.png"/><p>


### 欢迎大家往我的私有CocoaPods仓库提交自己非越狱插件哦~~  
### https://github.com/AloneMonkey/MonkeyDevSpecs
### https://github.com/AloneMonkey/MonkeyDevPod

