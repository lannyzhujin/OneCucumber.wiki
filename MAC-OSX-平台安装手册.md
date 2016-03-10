
##### - 确认[安装ruby](https://www.ruby-lang.org/zh_cn/downloads/)环境, 2.0或以上即可：
```
ruby --version
```
    
##### - 安装homebrew，参考http://brew.sh/
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

##### - 安装Cucumber及appium库环境：
```
gem update --system
gem update bundler
gem uninstall -aIx appium_lib
gem install --no-rdoc --no-ri appium_lib
gem install rspec
brew install node
gem install cucumber
```

##### - 安装jdk1.7或以上

##### - 安装并启动appium server：
```
npm install -g appium  # get appium
npm install wd         # get appium client
appium &               # start appium
```
   或者点击Appium应用程序中的[Launch]按钮

##### - 安装AndroidSDK
[Android 设置指南](http://appium.io/slate/en/master/?ruby#android-setup)

##### - 检查appium环境是否可用，检查结果无错误即可
```
npm install appium-doctor -g
appium-doctor
```

##### - 连接Android真机或者模拟器
执行如下命令，可以看到通过USB端口连接的android真机或者已经启动成功的模拟器的deviceName
```
 adb devices
```
 
##### - 如果需要Onecucumber访问Oracle的话，
   - [执行Ruby-oci8安装](http://stackoverflow.com/questions/11894194/how-to-install-ruby-oci8)。
   - 打开如下2个文件中的require 'oci8'的注释
     - OneCucumber/features/step_definitions/ios_simulator.rb
     - OneCucumber/features/step_definitions/android_simulator.rb
   - 修改OneCucumber/features/support/env.rb中的ORACLE_ADDRESS = '//your.oracle.db.domain.name.com:1521/your-db-name'

##### - 安装xcode中的iOS模拟器
 - 模拟器安装：安装完成Xcode以后，创建一个新项目进入Xcode主界面，通过菜单[Xcode]-[Preferences…]进入参数设置，选择Downloads页面，下载需要使用的模拟器iOS版本。
 - 启动模拟器：可以通过Xcode主菜单、ctrl+点击Xcode dock图标等多种方式启动模拟器

##### - 下载OneCucumber源码：
```
git clone https://github.com/lannyzhujin/OneCucumber.git
```

##### - 添加你的被测设备
   - 在OneCucumber/config/cucumber.yml中添加你的设备，如
     YOUR-DEVICE:  IDEVICENAME='YOUR-DEVICE'
   - 在OneCucumber/features/support/目录下创建一个新设备的目录及appium.txt文件
     OneCucumber/features/support/YOUR-DEVICE/appium.txt
   - 修改appium.txt中的配置
     - 修改被测android应用安装包的.apk
       如将OneCucumber/features/support/nubia-5_0/appium.txt文件中app的配置修改为
       app = "/Users/yourusername/Downloads/zcjb-yy.apk"
     - 修改被测iOS应用安装包的.app路径
       如将OneCucumber/features/support/iphone6s-9_0/appium.txt文件中app的配置修改为
       app = "/Users/yourusername/Downloads/zcjb-yy.app"
     - android版本需要修改对应device name
       如将OneCucumber/features/support/nubia-5_0/appium.txt文件中deviceName的配置修改为adb命令返回的机器名
       deviceName = "YOUR_CONNECTED_DEVICE_NAME"

##### - 在项目根目录中执行用例即可,例如：
```
cucumber -p nubia-5_0
cucumber -p iphone6s-9_0
cucumber -p YOUR-DEVICE
cucumber features/ios_client.feature -p iphone6s-9_0
```
