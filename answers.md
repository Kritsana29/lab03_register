# Lab L3 · answers.md (TH)

ชื่อ-สกุล: นายกฤษณะ ภิรมย์
รหัสนักศึกษา: 67109116
ลิงก์ repo: https://github.com/Kritsana29/lab03_register



## Q1 · Requirement → โค้ด
เลือก AC หนึ่งข้อจาก AC3–AC5 ชี้บรรทัดใน `validators.dart` ที่ทำให้ผ่าน และบอกว่า test ใด (ชื่อ test หรือแถวในตาราง) ตรวจ AC นั้น ถ้า requirement เปลี่ยนเป็น “รหัส 8 หลักพอดี” ต้องแก้ตรงไหน?

ฉันเลือก AC3 ใน validateStudentId ตรวจว่ารหัสเป็นตัวเลข และยาว 7–10 หลัก ฉันทดสอบ 66a2345 และ 661234 ถ้าต้องการรหัส 8 หลักพอดี จะแก้เงื่อนไขความยาวในฟังก์ชันนี้


## Q2 · Event flow
ไล่ตั้งแต่กด Register จนเห็น SnackBar มีอะไรทำงานตามลำดับ? ทำไม `_count++` ต้องอยู่ใน `setState` แต่การแสดง SnackBar ไม่ต้อง?

เมื่อกด Register ระบบตรวจทุกช่องก่อน ถ้าข้อมูลไม่ผ่านจะแสดง error ถ้าผ่านจะเพิ่ม count แสดง SnackBar แล้วล้างช่อง ใช้ setState เพื่อให้ count บนหน้าจออัปเดต ส่วน SnackBar สั่งแสดงได้โดยตรง


## Q3 · ลำดับการตรวจและค่าขอบ
ทำไม `validateStudentId` ตรวจ ว่าง → ตัวเลข → ความยาว ตามลำดับนี้? เลือกค่าขอบ 2 ค่าของ Year และ 2 ค่าของ Student ID ที่คุณทดสอบ แล้วบอกว่าทำไมเลือกค่านั้น

ตรวจค่าว่าง → ตรวจตัวเลข → ตรวจความยาว เพื่อบอกสาเหตุที่ผิดให้ชัดเจน ฉันทดสอบ Year 0 กับ 1 และ Student ID 6 กับ 7 หลัก เพื่อดูค่าที่ไม่ผ่านและค่าที่เริ่มผ่าน


## ตารางทดสอบ

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| AC1 | ทุกช่องว่าง กด Register | “Required” 4 ช่อง ไม่มี SnackBar | ผ่าน: ขึ้น Required 4 ช่อง ไม่มี SnackBar และ count เป็น 0 |
| AC2 | Name “  Nok  ” ช่องอื่นถูก | SnackBar “Registered: Nok (6612345)” |ผ่าน: SnackBar แสดง Registered: Nok (6612345)  |
| AC3 | Student ID “66a2345” | “Digits only” | 	ผ่าน: ขึ้น Digits only |
| AC3 | Student ID “661234” (6 หลัก) | “Must be 7–10 digits” |	ผ่าน: ขึ้น Must be 7–10 digits  |
| AC4 | Email “nok@mail” | “Invalid email” |	ผ่าน: ขึ้น Invalid email  |
| AC5 | Year 0 แล้ว 9 | “Must be 1–8” ทั้งสองค่า |	ผ่าน: ทั้งสองค่าขึ้น Must be 1–8  |
| AC5 | Year 1 แล้ว 8 | ผ่าน ไม่มี error | 	ผ่าน: ไม่มี error |
| AC6 | กรอกถูกทุกช่อง กด Register | SnackBar ช่องว่างหมด “Registered: 1” |	ผ่าน: ขึ้น SnackBar ช่องถูกล้าง และ count เป็น 1 |

## การใช้ AI
ใช้ ChatGPT ช่วยอธิบายขั้นตอนทำ Lab และทำความเข้าใจ
---
