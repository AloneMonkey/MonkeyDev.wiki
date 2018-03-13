### Usage

Open `Xcode`, select `File - New - Project...`, select a template to start.

![image](http://7xtdl4.com1.z0.glb.clouddn.com/script_1520948902020.png)

# Logos Tweak
![](http://7xtdl4.com1.z0.glb.clouddn.com/WX20170713-192219.png)

Write code to `logos.xm`, Usage reference [Logos](http://iphonedevwiki.net/index.php/Logos), This file will be converted into `logos.mm`, Then compile it.

`control`: This file is used to configure the package info, such as versio, description, author and so on.
`logos.plist`: Target app bundle id to insert dylib.

Build Settings:

![image](http://7xtdl4.com1.z0.glb.clouddn.com/script_1520949131335.png)

see:[配置说明](https://github.com/AloneMonkey/MonkeyDev/wiki/配置说明)

Compile: `Commonand + B`

Install: 

* `Commonand + B` with `Debug`
* `Command + Shift + i` with `Release`， disable log output

Custom Build Settings:

![image](http://7xtdl4.com1.z0.glb.clouddn.com/script_1499525830459.png)

default value:
ip: `localhost`
port: `22`

The Bash profile file also can export variable。

`~/.zshrc` or ` ~/.bash_profile` or others.

```
export MonkeyDevDeviceIP=
export MonkeyDevDevicePort=
```

use `idevicesyslog` or `console.app` to show log output.