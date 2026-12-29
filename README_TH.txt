LEONIDA MAP - Android project

โปรเจกต์นี้ห่อแผนที่ HTML เวอร์ชันล่าสุดไว้ในแอป Android ด้วย WebView
ชื่อแอป: LEONIDA MAP
Package: com.leonidamap.app

วิธีสร้าง APK ด้วย Android Studio:
1. ติดตั้ง Android Studio และ Android SDK Platform 35
2. เปิดโฟลเดอร์ LEONIDA_MAP_Android_Project ใน Android Studio
3. รอ Gradle Sync และติดตั้งส่วนประกอบที่ Android Studio แจ้ง
4. เลือก Build > Build Bundle(s) / APK(s) > Build APK(s)
5. ไฟล์ APK จะอยู่ที่ app/build/outputs/apk/debug/app-debug.apk

หมายเหตุ:
- แอปต้องใช้อินเทอร์เน็ตเพื่อโหลดแผนที่ tiles, Leaflet และข้อมูลสถานที่/ภาพออนไลน์
- ข้อมูลและภาพภายนอกขึ้นกับความพร้อมให้บริการของเว็บไซต์ต้นทาง
- โปรเจกต์นี้เป็น source project ยังไม่ใช่ไฟล์ APK ที่คอมไพล์แล้ว

วิธีสร้าง APK โดยใช้มือถือ Android อย่างเดียว (ไม่ต้องมีคอม)
1. สมัคร/เข้าสู่ระบบ GitHub ที่ https://github.com
2. สร้าง Repository ใหม่ ตั้งชื่อ LEONIDA-MAP และเลือก Public หรือ Private ก็ได้
3. ในหน้า Repository เลือก Add file > Upload files แล้วอัปโหลดไฟล์ทั้งหมดภายในโฟลเดอร์โปรเจกต์นี้
   (ต้องเห็นไฟล์ build.gradle, settings.gradle, app/ และ .github/workflows/android.yml อยู่ระดับบนสุด)
4. กด Commit changes และรอให้ GitHub Actions ทำงาน
5. เปิดแท็บ Actions > Build LEONIDA MAP APK > เลือกรอบที่สำเร็จ
6. เลื่อนลงส่วน Artifacts แล้วแตะ LEONIDA-MAP-APK เพื่อดาวน์โหลด ZIP
7. แตก ZIP ในมือถือ แล้วแตะ app-debug.apk เพื่อติดตั้ง

หาก GitHub ถามให้เปิดใช้งาน Actions ให้เลือกเปิดใช้งานก่อน
หมายเหตุ: workflow นี้ใช้ GitHub-hosted runner สร้าง APK บนคลาวด์ ไม่ต้องติดตั้ง Android Studio ในมือถือ
