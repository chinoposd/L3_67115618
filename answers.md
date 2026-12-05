# Lab L3 · answers.md

ชื่อ-สกุล: wasutorn aungsupanich

รหัสนักศึกษา: 67115618

ลิงก์ repo: https://github.com/chinoposd/L3_67115618

## Q1 · Requirement → โค้ด

ผมเลือก AC3 เรื่องรหัสนักศึกษา ใน `validators.dart` บรรทัด 18 ตรวจว่าค่ามีเฉพาะตัวเลข ถ้าไม่ใช่จะคืน `Digits only` และบรรทัด 19 ตรวจว่าความยาวอยู่ในช่วง 7–10 หลัก ถ้าอยู่นอกช่วงจะคืน `Must be 7–10 digits` เทสต์ที่ตรวจคือ `AC3: student ID with a letter is Digits only` และ `AC3: 6 and 11 digits are rejected, 7 and 10 are OK` รวมถึงแถว AC3 ในตารางด้านล่าง

ถ้า requirement เปลี่ยนเป็น “รหัส 8 หลักพอดี” ผมจะเปลี่ยนเงื่อนไขบรรทัด 19 เป็น `if (text.length != 8)` และเปลี่ยนข้อความเป็น `Must be 8 digits` จากนั้นแก้เทสต์ความยาวให้ 7 กับ 9 หลักไม่ผ่าน และ 8 หลักผ่าน ส่วนบรรทัดตรวจตัวเลขยังใช้เหมือนเดิม

## Q2 · Event flow

เมื่อกด Register ปุ่มจะเรียก `_register()` จากนั้น `validate()` เรียก validator ของทั้ง 4 ช่อง ถ้ามีช่องใดไม่ผ่าน ฟังก์ชันจะ `return` และแสดงข้อความ error ใต้ช่องนั้น โดยตัวนับไม่เพิ่มและไม่มี SnackBar ถ้าทุกช่องผ่าน โค้ดจะอ่าน Name กับ Student ID และ `trim()` ช่องว่าง แล้วเรียก `setState(() => _count++)` ทำให้ Flutter เรียก `build()` ใหม่และข้อความ `Registered: n` เปลี่ยน ต่อมาจึงเรียก `ScaffoldMessenger` เพื่อแสดง SnackBar แล้วล้าง controller ทั้ง 4 ช่อง

`_count++` ต้องอยู่ใน `setState` เพราะ `_count` เป็นข้อมูลที่ `build()` ใช้แสดงบนจอ Flutter จึงต้องได้รับแจ้งให้ rebuild ส่วน SnackBar ไม่ต้องอยู่ใน `setState` เพราะ `ScaffoldMessenger.showSnackBar()` เป็นคำสั่งให้ระบบแสดง SnackBar โดยตรง ไม่ได้รอให้ `build()` อ่านค่าจากตัวแปร state

## Q3 · ลำดับการตรวจและค่าขอบ

`validateStudentId` ตรวจ ว่าง → ตัวเลข → ความยาว เพราะควรแจ้งสาเหตุที่ชัดที่สุดก่อน ถ้าค่าว่างควรได้ `Required` ไม่ใช่ `Digits only` และถ้ามีตัวอักษรควรได้ `Digits only` ก่อนตรวจจำนวนหลัก การตรวจความยาวจึงทำเมื่อแน่ใจแล้วว่าค่าเป็นตัวเลขทั้งหมด

ค่าขอบของ Year ที่ผมทดสอบคือ 0 และ 1 เพราะ 0 อยู่นอกช่วงพอดีและต้องไม่ผ่าน ส่วน 1 เป็นค่าต่ำสุดที่ต้องผ่าน ค่าขอบของ Student ID คือ `661234` (6 หลัก) และ `6612345` (7 หลัก) เพราะ 6 หลักอยู่ต่ำกว่าขั้นต่ำพอดีและต้องไม่ผ่าน ส่วน 7 หลักเป็นความยาวต่ำสุดที่ต้องผ่าน เทสต์ยังตรวจขอบด้านบนด้วย Year 8/9 และ Student ID 10/11 หลัก

## ตารางทดสอบ

ผลจริงด้านล่างมาจากการรัน `flutter test` และตรวจภาพ S1/S2 จาก Flutter Web release build

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| AC1 | ทุกช่องว่าง กด Register | “Required” 4 ช่อง ไม่มี SnackBar | ผ่าน: พบ “Required” 4 ช่อง ไม่พบ SnackBar และยังเป็น “Registered: 0” |
| AC2 | Name “  Nok  ” ช่องอื่นถูก | SnackBar “Registered: Nok (6612345)” | ผ่าน: SnackBar แสดง “Registered: Nok (6612345)” โดยตัดช่องว่างแล้ว |
| AC3 | Student ID “66a2345” | “Digits only” | ผ่าน: แสดง “Digits only” และไม่มี SnackBar |
| AC3 | Student ID “661234” (6 หลัก) | “Must be 7–10 digits” | ผ่าน: แสดง “Must be 7–10 digits” และไม่มี SnackBar |
| AC4 | Email “nok@mail” | “Invalid email” | ผ่าน: แสดง “Invalid email” และไม่มี SnackBar |
| AC5 | Year 0 แล้ว 9 | “Must be 1–8” ทั้งสองค่า | ผ่าน: ทั้ง 0 และ 9 คืน “Must be 1–8” |
| AC5 | Year 1 แล้ว 8 | ผ่าน ไม่มี error | ผ่าน: ทั้ง 1 และ 8 ไม่คืน error |
| AC6 | กรอกถูกทุกช่อง กด Register | SnackBar ช่องว่างหมด “Registered: 1” | ผ่าน: SnackBar แสดงข้อมูล ช่องทั้ง 4 ถูกล้าง และตัวนับเป็น “Registered: 1” |

## การใช้ AI

ใช้ ChatGPT Codex ช่วยอ่าน acceptance criteria และสไลด์ ตรวจความสอดคล้องของโค้ด เขียนโค้ดตั้งต้น รัน unit/widget tests และช่วยร่างคำอธิบาย ผมตรวจผลทดสอบและต้องอ่านโค้ดทุกส่วนให้สามารถอธิบายการทำงานด้วยคำพูดของตนเองได้
