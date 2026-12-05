# Home WiFi: UPI वाउचर ऐप

www/index.html में पूरा ऐप है (ग्राहक पेज + एडमिन डैशबोर्ड, UPI मैन्युअल पेमेंट, BSNL/Airtel/Jio नेट, ऑफर वाले पैकेज)।
एडमिन का शुरुआती PIN: 1234 (सेटिंग में बदल लें)। सेटिंग में अपनी UPI ID ज़रूर डालें।

## APK बनाने के 2 तरीके

### तरीका 1: बिना कंप्यूटर सेटअप (GitHub से)
1. github.com पर नया रिपॉज़िटरी बनाएँ और इस फ़ोल्डर की सारी फ़ाइलें अपलोड करें (.github फ़ोल्डर समेत)।
2. Actions टैब > "Build APK" > Run workflow दबाएँ।
3. 5-8 मिनट बाद रन खोलें, नीचे Artifacts में home-wifi-apk डाउनलोड करें। उसमें app-debug.apk मिलेगी।

### तरीका 2: कंप्यूटर पर
Node.js 20, Java 21 और Android Studio चाहिए।

    npm install
    npx cap add android
    npx cap sync android
    cd android && ./gradlew assembleDebug

APK यहाँ बनेगी: android/app/build/outputs/apk/debug/app-debug.apk

## ध्यान दें
- अभी डेटा फोन के अंदर (localStorage) सेव होता है। कई फोन के बीच डेटा साझा करने और असली इंटरनेट खोलने के लिए Backend + OpenWrt राउटर (openNDS) अगला कदम है।
- ऐप को इंटरनेट चाहिए (QR और फ़ॉन्ट ऑनलाइन लोड होते हैं)।
- Play Store के लिए debug की जगह signed release बनानी होगी।
