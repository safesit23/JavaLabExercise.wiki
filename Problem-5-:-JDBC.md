## SIT PhoneBook
สร้างตาราง Database ชื่อ sitphonebook 

โดยมี telephone (เบอร์โทรศัพท์), nickname (ชื่อเล่น), gen (รุ่น เช่น 23)

โดยกำหนดให้ telephone เป็น primaryid

หลังจากนั้นเขียนโปรแกรมเพื่อแก้ไขชื่อเล่น, เพิ่มข้อมูลในระบบ , ค้นหาเบอร์โทรผ่านชื่อ

เขียนแค่ Class PhoneController และ Class TestPhoneBook

**คำสั่งสร้างตาราง**

create table PhoneBook(
telephone varchar(10), nickname varchar(50), gen integer,
primary key(telephone)
);

ConnectionManager:
https://github.com/safesit23/JavaLabExercise/blob/master/MacProINT105/src/SitPhoneBook/ConnectionManager.java

KEY:
https://github.com/safesit23/JavaLabExercise/tree/master/MacProINT105/src/SitPhoneBook