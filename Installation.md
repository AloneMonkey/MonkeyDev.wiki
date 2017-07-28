# Prerequisites

* Install the latest [theos](https://github.com/theos/theos/wiki/Installation)

```
git clone --recursive https://github.com/theos/theos.git /opt/theos
```
* brew install ldid

```
brew install ldid
```
* SSH to jailbroken device without password(Skip this step，if you dont have a jailbroken device)

```
ssh-keygen -t rsa -P ''
ssh-copy-id -i /Users/username/.ssh/id_rsa root@ip
```

# Installation

select the Xcode to install:

```
sudo xcode-select -s /Applications/Xcode-beta.app
```

default Xcode to install:

```
xcode-select -p
```

install:
```
git clone https://github.com/AloneMonkey/MonkeyDev.git
cd MonkeyDev/bin
sudo ./md-install
```