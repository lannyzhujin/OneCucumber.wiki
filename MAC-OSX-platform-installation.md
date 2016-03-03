
###Installation
 - Install ruby
    https://www.ruby-lang.org/en/downloads/
    
 - Install Cucumber
```
gem install cucumber
```

 - Install Appium, and start appium server：
```
appium &
```
   or click the [Launch] button in Appium application

 - Install AndroidSDK
Please refer to http://developer.android.com/sdk/installing/index.html?pkg=tools 

 - Connect real Android phone or simulator
    Execute the following command, you will see the deviceName returns from you android phone or simulator
```
 adb devices
```
 
 - Install iOS simulator in Xcode
    - Simulator installation: After install your Xcode, click the [Xcode]-[Preferences…] menu, select Downloads tab, download any iOS simulator you want.
    - Start simulator: Simulator can be start from Xcode main menu or ctrl+click Xcode icon in launch pad.

 - Download OneCucumber code:
```
git clone https://github.com/lannyzhujin/OneCucumber.git
```
 - Add your device under test
   - Add your device in OneCucumber/config/cucumber.yml file, like
     YOUR-DEVICE:  IDEVICENAME='YOUR-DEVICE'
   - Create folder named "YOUR-DEVICE" under OneCucumber/features/support/ and add a appium.txt file
     like: OneCucumber/features/support/YOUR-DEVICE/appium.txt
   - Edit configuration in appium.txt
     - Edit the android .apk installation package path
       Eg. edit the OneCucumber/features/support/nubia-5_0/appium.txt file
       app = "/Users/yourusername/Downloads/zcjb-yy.apk"
     - Edit the iOS .app installation package path
       Eg. edit the OneCucumber/features/support/iphone6s-9_0/appium.txt file
       app = "/Users/yourusername/Downloads/zcjb-yy.app"
     - Change the device name of android test
       Eg. change the OneCucumber/features/support/nubia-5_0/appium.txt file
       deviceName = "YOUR_CONNECTED_DEVICE_NAME"

 - Execute commands in project's root directory
```
cucumber -p nubia-5_0
cucumber -p iphone6s-9_0
cucumber -p YOUR-DEVICE
cucumber features/ios_client.feature -p iphone6s-9_0
```

