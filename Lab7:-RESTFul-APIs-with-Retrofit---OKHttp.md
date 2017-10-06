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

compile 'com.github.bumptech.glide:glide:4.1.1'
annotationProcessor 'com.github.bumptech.glide:compiler:4.1.1' 

Dependencies สองตัวนี้ช่วยให้ดึงรูปภาพมาได้


***
Recycler View ใช้ช่วยจัดกริดได้
ประกอบด้วย
1. RecyclerView
3. Adapter 
2. ItemView 

การบ้าน กดปุ่มทำเป็น List สลับกับ grid
List : เป้นแนวตั้งดังนั้นมีคอมเม้นข้อความ like, comment แสดง
Grid แสดงภาพปกติ : เพิ่มเลข จำนวน like , comment บนภาพทับไปเลย

เปลี่ยน User ได้ ! ทำปุ่ม