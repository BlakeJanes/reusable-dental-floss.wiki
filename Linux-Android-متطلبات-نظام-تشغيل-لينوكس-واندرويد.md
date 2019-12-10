# تحميل الحزم للتثبيت
###  :تحتاج الى تثبيت الآتي
   - (Git) جت
   - (Python 2.7)بايثون
   - nodejs نود 
   - npm 

>  :لكن يمكنك تحميل يارن من هنا (yarn) افضل من تثبيت يارن npm تثبيت

 https://yarnpkg.com/lang/en/docs/install/.

 :عليك تنفيذ الآتي (ubuntu) اذا كنت تستخدم يوبنتو 

  > `apt-get install build-essential libgnome-keyring-dev python-setuptools npm`

  [clone and initialize the repo](https://github.com/brave/brave-browser/wiki#clone-and-initialize-the-repo) :بعد انتهائك من الخطوه الماضيه يجب عليك تثبيت الملفات من هنا 

:عليك تنفيذ هذي الخطوة `npm run init` :بعد انتهائك من هذي الخطوه 
    
    # cd to brave-browser repo root
    ./src/build/install-build-deps.sh

:اذا ظهرت لك مشاكل عند تنفيذ الخطوه الماضيه، نفذ الآتي

`./src/build/install-build-deps.sh --unsupported`

:اذا كنت تستخدم اندرويد استخدم الآتي

`./src/build/install-build-deps-android.sh`

## مشاكل التثبيت 
[Checking out and Building Chromium on Windows](https://chromium.googlesource.com/chromium/src/+/master/docs/windows_build_instructions.md) :اذا كنت تعاني من مشاكل اضافيه في التثبيت يمكنك الدخول الى هنا
 ## تثبيت الحزم في اندرويد
:اذا كنت تستخدم جهاز اندرويد نفذ الآتي

`./src/build/android/adb_install_apk.py ./src/out/android_Debug_x86/apks/Bravex86.apk`