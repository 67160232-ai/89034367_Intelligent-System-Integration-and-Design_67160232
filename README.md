# Lab 02 — My First Intelligent System Integration

**รายวิชา:** 89034367 Intelligent System Integration and Design  
**ชื่อ-นามสกุล:** ______________________________  
**รหัสนักศึกษา:** 67160335  
**วันที่อ้างอิง:** 2026-12-02 (วันพุธ), Asia/Bangkok

## 1. วิธีติดตั้งและรัน
1. ติดตั้ง Python 3.11 ขึ้นไป แล้วเปิด Terminal ที่โฟลเดอร์หลักของงาน
2. ติดตั้งไลบรารีด้วย `python -m pip install -r 03_Starter_Code/requirements.txt`
3. เปิด Terminal ที่ `04_Mock_Services` แล้วรัน `python schedule_service.py` และอีก Terminal รัน `python room_service.py`
4. เปิด Terminal ที่ `03_Starter_Code` แล้วรัน `python main.py`
5. เปิด `http://127.0.0.1:7860` เพื่อใช้งาน Personal Smart Campus Assistant

## 2. สิ่งที่ทำสำเร็จ
- Task A: พัฒนา REST API Client สำหรับ Schedule Service และ Room Service โดยใช้ HTTP GET, query parameters และ request timeout พร้อมจัดการ connection error, HTTP error และ JSON ที่ไม่ถูกต้อง
- Task B: พัฒนา Integration Controller เพื่อหาเวลาเลิกเรียนล่าสุด คำนวณช่วงค้นหาห้องไม่เกิน 2 ชั่วโมงและไม่เกิน 20:00 รวมถึงจัดการกรณีไม่มีคาบเรียนหรือเหลือเวลาน้อยกว่า 30 นาที
- Task C: พัฒนา Rule-Based Intent Router เพื่อจำแนกคำถามเป็น schedule, room, integrated และ unknown โดยตรวจ integrated ก่อน intent อื่น
- Task D: ใช้ Gradio UI ที่เตรียมไว้และตรวจการสร้าง UI ด้วย automated test
- Task E: จัดทำแผนภาพสถาปัตยกรรมและลำดับการทำงานของคำถามแบบ integrated

## 3. ผลการทดสอบ
รันคำสั่ง `python -m pytest -v` จาก `03_Starter_Code`

**ผลจริง:** `51 passed` — ไม่มี test ที่ failed  
ภาพหลักฐานอยู่ใน `screenshots/01_pytest_passed.png`

## 4. ลำดับการทำงานของคำถามข้อ 3
1. ผู้ใช้กรอกรหัสนักศึกษาและถามว่าหลังเรียนเสร็จมีห้องว่างหรือไม่ผ่าน Gradio UI
2. Intent Router ตรวจพบว่าเป็นคำถามแบบ integrated แล้วส่งต่อให้ Integration Controller
3. Controller เรียก Schedule API ผ่าน REST Client เพื่อดึงตารางเรียนของวันที่ 2026-12-02 และหาเวลาเลิกเรียนล่าสุด
4. Controller คำนวณช่วงเวลาค้นหา 2 ชั่วโมง (ไม่เกินเวลาปิด 20:00) แล้วเรียก Room API เพื่อค้นหาห้องที่ว่างตลอดช่วง
5. Controller รวมผลเป็นข้อความภาษาไทยและส่งกลับไปแสดงบน UI

ตัวอย่างข้อมูลทดสอบใน Mock Service (student_id 65010001): เรียนเสร็จ 15:00 จึงค้นหาห้องช่วง 15:00–17:00

## 5. คำถามจากการสำรวจ API
**(ก) สองบริการนี้ต่างกันอย่างไร?**  
Schedule Service ให้ข้อมูลตารางเรียนของนักศึกษา โดยรับ student_id และวันที่ ส่วน Room Availability Service ให้ข้อมูลห้องที่ว่าง โดยรับวันที่ เวลาเริ่มต้น และเวลาสิ้นสุด

**(ข) ทำไมคำถามข้อ 3 ใช้บริการเดียวไม่ได้?**  
เพราะ Schedule Service รู้เฉพาะตารางเรียนและเวลาเลิกเรียน แต่ไม่มีข้อมูลการจองห้อง ขณะที่ Room Service ไม่รู้ว่านักศึกษาเลิกเรียนกี่โมง จึงต้องใช้ Controller เชื่อมข้อมูลจากทั้งสองบริการเข้าด้วยกัน

## 6. ปัญหาที่พบและวิธีแก้
เริ่มต้นทดสอบไม่ได้เพราะเครื่องยังไม่มี pytest จึงติดตั้ง dependencies ตาม requirements.txt ก่อน จากนั้นรัน pytest ใหม่และทดสอบผ่านครบ 51 รายการ

## 7. ส่วนเสริม Gemini
ไม่ได้เปิดใช้งาน Gemini เนื่องจากเป็นส่วนเสริมที่ไม่จำเป็นต่อคะแนนหลัก และ Rule-Based Router สามารถทำงานตามโจทย์ได้ครบถ้วน

## 8. หมายเหตุการส่ง
- ไม่แก้ไขไฟล์ใน `04_Mock_Services/` และ `03_Starter_Code/tests/`
- ไม่ใส่ API key หรือไฟล์ `.env` ในชุดส่ง
- ภาพหน้าจอ UI เป็นผลจากการรันแอปจริง ส่วนภาพทดสอบเป็นผลจาก pytest จริง
