Intent and Filter
ใช้ Intent เพื่อโยน Activity หนึ่ง ไปยัง . Activity อื่น
กลับมาหน้าเดิมใช้Finish เพื่อจบการทำงานของ Intent จะทำให้กลับไปยังหน้าหลักที่เรียกใช้
ส่ง Object ไปยัง Activity ผ่าน Serializable ช้าเพราะนำมาทั้งชุดข้อมูล เปลือง Memory มากๆๆๆๆ, Parcelable นำ Value มาทีละตัวตามลำดับที่ส่ง