# خطوات التثبيت

###                                                                                                             :تثبيت المتطلبات
###                                                                             .يجب عليك تثبيت المتطلبات قبل البدء في عمليه التثبيت الاساسيه
###                                                                                     اضغط على نظام التشغيل الخاص بك، واتبع الخطوات
- [macOS](https://github.com/brave/brave-browser/wiki/macOS-Development-Environment) نظام تشغيل ابل
- [Windows](https://github.com/brave/brave-browser/wiki/Windows-Development-Environment) نظام تشغيل وندوز
- [Linux/Android](https://github.com/brave/brave-browser/wiki/Linux-Development-Environment) نظام تشغيل لينوكس واندرويد

# تنزيل الملفات وتثبيها

###                                                          :عن طريق تنفيذ الآتي(github) بعد تثبيتك للمتطلبات، يجب عليك تنزيل الملفات من الموقع 
       
    git clone git@github.com:brave/brave-browser.git

###                                                                                           :ثم قم بتثبيت الملفات عن طريق تنفيذ الآتي
    cd brave-browser
    npm install
    # الملف سيأخذ ثلاثين دقيقه للتنزيل
    
    npm run init

###                                                                                  :اذا كنت تستخدم نظام التشغيل اندرويد للبناء استخدم الآتي
    
    npm run init -- --target_os=android --target_arch=arm

       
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


