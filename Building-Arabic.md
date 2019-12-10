# خطوات التثبيت

###                                                                                                             :تثبيت المتطلبات
###                                                                             .يجب عليك تثبيت المتطلبات قبل البدء في عمليه التثبيت الاساسيه
###                                                                                     اضغط على نظام التشغيل الخاص بك، واتبع الخطوات
- [macOS](https://github.com/BlakeJanes/reusable-dental-floss/wiki/%5BmacOS%5D%D8%A7%D9%84%D9%85%D8%AA%D8%B7%D9%84%D8%A8%D8%A7%D8%AA-%D9%84%D9%86%D8%B8%D8%A7%D9%85-%D8%AA%D8%B4%D8%BA%D9%8A%D9%84-%D8%A7%D8%A8%D9%84) نظام تشغيل ابل
- [Windows](https://github.com/BlakeJanes/reusable-dental-floss/wiki/Windows%D9%85%D8%AA%D8%B7%D9%84%D8%A8%D8%A7%D8%AA-%D9%86%D8%B8%D8%A7%D9%85-%D8%AA%D8%B4%D8%BA%D9%8A%D9%84-%D9%88%D9%86%D8%AF%D9%88%D8%B2) نظام تشغيل وندوز
- [Linux/Android](https://github.com/BlakeJanes/reusable-dental-floss/wiki/Linux-Android-%D9%85%D8%AA%D8%B7%D9%84%D8%A8%D8%A7%D8%AA-%D9%86%D8%B8%D8%A7%D9%85-%D8%AA%D8%B4%D8%BA%D9%8A%D9%84-%D9%84%D9%8A%D9%86%D9%88%D9%83%D8%B3-%D9%88%D8%A7%D9%86%D8%AF%D8%B1%D9%88%D9%8A%D8%AF) نظام تشغيل لينوكس واندرويد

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


