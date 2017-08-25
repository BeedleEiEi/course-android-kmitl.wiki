MVC
-----------
Android Architecture เป็น Single Thread (Main Thread)
Main Thread มี blocking operation อาจทำให้รอใช้นาน จึงพัฒนามาใช้เป็น Blackground Thread ให้ทำงานเบื้องหลังได้
Model : ส่วนแสดง Data, Database
View : ส่วนแสดงข้อมูลที่มีการเปลี่ยนแปลง Extend มาจาก View class
Controller : ส่วนควบคุม . action event ซึ่งควบคุม view ด้วยเช่นกัน
--------------
String ใน Android Studio เมื่อมีการใช้งาน String ควรเก็บไว้ที่ @string/resource เพื่อเก็บค่าไว้ที่เดียวเมื่อมีการเปลี่ยนแปลงจะได้ง่าย
--------------
awesome android UI
Android Arsenal
--------------
งาน
* สามารถวาด Dot ได้แบบ Workshop
* สามารถวาด Dot ตามจำนวนการกดปุ่ม
* สามารถลบ Dot แต่ละันได้
* สามารถลบ Dot ทั้งหมดได้
* เพิ่ม Dot ด้วยการ touch/press ที่ DotView
* เขียน Wiki ในหน้า Lb03 เพื่ออธิบายสิ่งที่ได้เรียนรู้และทำ workshop