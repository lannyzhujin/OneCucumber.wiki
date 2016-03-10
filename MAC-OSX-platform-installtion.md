
##### - Verify [Install ruby](https://www.ruby-lang.org/zh_cn/downloads/) environment, 2.0 above is fine：
```
ruby --version
```
    

##### - Install homebrew. see http://brew.sh/
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
##### - Install Cucumber and appium lib
```
gem update --system
gem update bundler
gem uninstall -aIx appium_lib
gem install --no-rdoc --no-ri appium_lib
gem install rspec
brew install node
gem install cucumber
```

##### - Install jdk1.7 or above

##### - Install and start appium server：
```
npm install -g appium  # get appium
npm install wd         # get appium client
appium &               # start appium
```
   or click the [Launch] button in Appium application

##### - Install AndroidSDK
[Android Setup instruction](http://appium.io/slate/en/master/?ruby#android-setup)

##### - Check if appium environment is good.
```
npm install -g appium-doctor 
appium-doctor
```

##### - Connect real Android phone or simulator
Execute the following command, you will see the deviceName returns from you android phone or simulator
```
 adb devices
```

##### - If you need Onecucumber to access Oracle DB
   - [Install Ruby-oci8 lib](http://stackoverflow.com/questions/11894194/how-to-install-ruby-oci8)
   - Uncomment "require 'oci8'" of below two files
     - OneCucumber/features/step_definitions/ios_simulator.rb
     - OneCucumber/features/step_definitions/android_simulator.rb
   - Modify line ORACLE_ADDRESS = '//your.oracle.db.domain.name.com:1521/your-db-name' in OneCucumber/features/support/env.rb file.

##### - Install iOS simulator in Xcode
 - Simulator installation: After install your Xcode, click the [Xcode]-[Preferences…] menu, select Downloads tab, download any iOS simulator you want.
 - Start simulator: Simulator can be start from Xcode main menu or ctrl+click Xcode icon in launch pad.

##### - Download OneCucumber code:
```
git clone https://github.com/lannyzhujin/OneCucumber.git
```
##### - Add your device under test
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

##### - Execute commands in project's root directory
```
cucumber -p nubia-5_0
cucumber -p iphone6s-9_0
cucumber -p YOUR-DEVICE
cucumber features/ios_client.feature -p iphone6s-9_0
```
