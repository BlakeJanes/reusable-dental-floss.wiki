#                                                                                                                      المتطلبات

##                                                                                       :لتثبيت محرك بريف، عليك بتثيت المتطلبات الآتيه اولاًِ

### 1- اكس كود(Xcode)

                                                                             :يمكنك تثبيت اكس كود عن طريق ابل ستور او عن طريق تثبيتك الآتي
      xcode-select --install
                            .       (system requirements)هناك الكثير من التفاصيل والشروط التي توجد في متصفح كروميوم، لا تتبع أي خطوه بعد متطلبات النظام
      https://chromium.googlesource.com/chromium/src/+/lkgr/docs/mac_build_instructions.md#system-requirements

### 2-                                                                                                       نود جي اس(nodejs)
### 3-                                                                                                       يارن(yarn) او npm
### 4-                                                                                     حزمة جت الأصدار2.17.0(Git >= 2.17.0)
                                                          .عليك تثبيت اخر نسخه من هذا الأصدار، لأن عدم تثبيت اخر نسخه سيؤدي الي مشاكل في التثبيت

# :OSX SDK تثبيت  

###                                                                              :تستطيع تحميلها من هنا OSX SDK تحتاج النسخه 10.14 من  
https://github.com/phracker/MacOSX-SDKs.
### :مثال على تثبيت الملف 
>          cd ~/Documents
>          git clone git@github.com:phracker/MacOSX-SDKs.git
>          sudo ln -s ~/Documents/MacOSX-SDKs/MacOSX10.14.sdk  
>          /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs