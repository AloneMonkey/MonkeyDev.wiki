# CocoaPods
MonkeyApp本身是支持CocoaPods集成第三方库的，但是可能有一些设置要修改下。

在MonkeyApp项目，这里假设项目名是`MonkeyPod`,在目录下新建文件`Podfile`写入内容:

```
target 'MonkeyPodDylib' do
     pod 'FLEX'
end
```
这里的Target要设置为动态库而不是App，然后执行`Pod install`。

# 编译参数修改

1. 如果你拖入的应用同时包含armv7和arm64架构，或者包含的架构和安装设备的架构一致。那么只需要将Target为动态库的`Build Settings`下`Build Active Architecture Only` Debug改成Yes。

2. 如果你拖入的应用砸壳的架构和安装设置架构不一致的话，比如只砸了armv7的架构，但是要安装到64位的机器，就需要把pod进来的所有有源码的库的`Build Settings`下`Build Active Architecture Only` Debug改成No，包括`Pods-xxxxDylib`这个Target。

# 运行效果
<img width="300px" height="300px" src="http://7xtdl4.com1.z0.glb.clouddn.com/script_1500909967471.png"/>
![](http://7xtdl4.com1.z0.glb.clouddn.com/script_1500909967471.png)



