# EEE CARE Android project

এটি Android Studio-তে খোলার মতো Android WebView project। HTML অ্যাপটি offline asset হিসেবে অন্তর্ভুক্ত।

## APK তৈরি
1. Android Studio ইনস্টল করে এই ZIP extract করুন।
2. Android Studio থেকে `EEECARE_Android_Source` ফোল্ডারটি Open করুন।
3. Gradle sync সম্পন্ন হতে দিন।
4. Build > Build Bundle(s) / APK(s) > Build APK(s) নির্বাচন করুন।
5. `app/build/outputs/apk/debug/app-debug.apk` ফাইলটি পাবেন।

এটি debug APK। Play Store release-এর জন্য release signing key প্রয়োজন।
