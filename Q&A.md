Q: 一个工程放了一个应用后，再放另外一个应用，第一个应用的内容没有删除？

A: 同一个工程在放不同的应用，要先`Product - Clean`一下，快捷键是`Command + Shit + k`。

Q: 编译提示找不到到libxxxDylib.dylib

A: 先指定一下依赖，选择`Build Phases`，点击`Target Dependencies`增加需要注入的动态库即可。如下:
![](http://7xtdl4.com1.z0.glb.clouddn.com/WX20170713-194938.png)