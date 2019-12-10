# خطوات التثبيت

###                                                                                                             :تثبيت المتطلبات
###                                                                             .يجب عليك تثبيت المتطلبات قبل البدء في عمليه التثبيت الاساسيه
###                                                                                     اضغط على نظام التشغيل الخاص بك، واتبع الخطوات
- [macOS]نظام تشغيل ابل(https://github.com/brave/brave-browser/wiki/macOS-Development-Environment)
- [Windows] نظام التشغيل وندوز(https://github.com/brave/brave-browser/wiki/Windows-Development-Environment)
- [Linux/Android] نظام التشغيل لينوكس واندرويد(https://github.com/brave/brave-browser/wiki/Linux-Development-Environment)

# Clone and initialize the repo

Once you have the prerequisites installed, you can get the code and initialize the build environment.
       
    git clone git@github.com:brave/brave-browser.git
    cd brave-browser
    npm install
    #this takes 30-45 minutes to run
    #the Chromium source is downloaded which has a large history
    npm run init

brave-core based android builds should use `npm run init -- --target_os=android --target_arch=arm` (or whatever cpu type you want to build for)

You can also set the target_os and target_arch for init and build using:

    npm config set target_os android
    npm config set target_arch arm
       
#                                                                                                          :(brave)تثبيت بريف
###                                                                                          :لبناء محرك بريف عليك تنفيذ الخطوات الآتيه  
###                                                                                                     :اول خطوه هي التنفيذ الآتي
    
     # start the debug compile
     npm run build
###                                                                                       (هذي الخطوه ستستغرق ثلاث ساعات على الاقل)

###                                                                                                          :ثم نفذ الخطوه الآتيه

     # start the release compile
     npm run build Release

###                                                                :في حال ان الخطوه الأخيره اخذت الكثير من الوقت يمكنك تنفيذ الآتي لتسريع الخطوه

     npm run build -- Release --debug_build=true --official_build=false

#                                                                                                         :(brave)تشغيل بريف
###                                                                              :لتثبيت التعديلات التي اجريتها على المحرك نفذ الخطوات الآتيه

   npm start

###                                                                                           :بعد الأنتهاء من الخطوه الماضيه، نفذ التالي

  npm start Release

#                                                                                                                :تحديث الحِزم

###                                                                                         :نفذ الخطوه الآتيه لنتزيل اخر التحديثات للحِزم

      npm run sync -- --all
### (ملاحظه:الحزم المنزله ستغير في ملفات الحِزم القديمه)


This repository holds the build tools needed to build the Brave desktop browser for macOS, Windows, and Linux.  In particular, it fetches and syncs code from the projects we define in `package.json` and `src/brave/DEPS`:

  - [Chromium](https://chromium.googlesource.com/chromium/src.git)
    - Fetches code via `depot_tools`.
    - sets the branch for Chromium (ex: 65.0.3325.181).
  - [brave-core](https://github.com/brave/brave-core)
    - Mounted at `src/brave`.
    - Maintains patches for 3rd party Chromium code.
  - [ad-block](https://github.com/brave/ad-block)
    - Mounted at `src/brave/vendor/ad-block`.
    - Implements Brave's ad-block engine.
  - [tracking-protection](https://github.com/brave/tracking-protection)
    - Mounted at `src/brave/vendor/tracking-protection`.
    - Implements Brave's tracking-protection engine.

## Build instructions

See the [Brave Wiki](https://github.com/brave/brave-browser/wiki).

## Downloads

You can [visit our website](https://brave.com/download) to get the latest stable release.

## Other repositories

For other versions of our browser, please see:

* iOS - [brave/brave-ios](https://github.com/brave/brave-ios)
* Android - [brave/browser-android-tabs](https://github.com/brave/browser-android-tabs)

## Community

[Join the Q&A community](https://community.brave.com/) if you'd like to get more involved with Brave. You can [ask for help](https://community.brave.com/c/support-and-troubleshooting),
[discuss features you'd like to see](https://community.brave.com/c/brave-feature-requests), and a lot more. We'd love to have your help so that we can continue improving Brave.

Help us translate Brave to your language by submitting translations at https://www.transifex.com/brave/brave/

Follow [@brave](https://twitter.com/brave) on Twitter for important news and announcements.
