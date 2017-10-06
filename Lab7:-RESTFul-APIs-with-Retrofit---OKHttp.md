## Android Network Library
***
• HttpsURLConnection (Official)
***

• Volley
***

• Retrofit + OKHttp
***

• Fast Android Networking
***
ใช้ JSON ในการจัดเก็บ เพราะอ่านง่าย เก็บเป็น Key Value
ประหยัด Bandwidth | Parse ข้อมูลได้ง่าย

## ใช้ retrofit เชื่อมต่อ internet

ต้องใส่ dependencies ด้วยทุกครั้ง
ใส่
`allprojects {
 repositories {
 jcenter()
 mavenCentral()
 maven { url 'https://maven.google.com' }
 }
} ` ลงใน build.gradle ของ project เพื่อให้โหลด Library จาก Google ได้