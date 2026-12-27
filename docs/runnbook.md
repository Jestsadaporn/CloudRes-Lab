# CloudRes Lab — Operations Runbook

## 1. ข้อมูลระบบ

- Environment: Azure Linux VM
- Services: App, Nginx และ Uptime Kuma
- การเข้าถึง: SSH ด้วย Key
- Public endpoint: URL ของ FixFlow
- วันที่อัปเดตล่าสุด: YYYY-MM-DD

## 2. ตรวจสถานะระบบ

เข้าสู่ VM แล้วรัน

    cd ~/CloudRes-Lab
    sudo docker compose -f compose.yaml -f compose.public.yaml ps

ผลที่คาดหวัง:
- App และ Nginx มีสถานะ Up
- Kuma มีสถานะ Up และ healthy

ตรวจเว็บไซต์และ /fixflow/health จาก Browser เพิ่มเติม

## 3. Backup Uptime Kuma

### สิ่งที่สำรอง

Docker Volume: cloudres-lab_kuma-data

### ขั้นตอน

1. หยุด Kuma ชั่วคราว
2. สำรองข้อมูล Volume เป็นไฟล์ .tar.gz
3. เริ่ม Kuma กลับ
4. ตรวจสถานะ Kuma
5. คัดลอกไฟล์สำรองออกจาก VM

### ผลที่ต้องตรวจ

- มีไฟล์ Backup และขนาดไฟล์ไม่เป็น 0
- Kuma กลับมาทำงาน
- มีสำเนาอยู่นอก VM

สถานะล่าสุด: บันทึกวันที่และผลที่ทดลองจริง

## 4. Restore Uptime Kuma

### ขั้นตอน

1. สร้าง Volume สำหรับทดสอบแยก
2. แตกไฟล์ Backup ลง Volume ทดลอง
3. เปิด Kuma ตัวทดลองโดยไม่เชื่อมต่อ Network
4. ตรวจสถานะและ Logs
5. ตรวจข้อมูล Monitor ใน Dashboard ด้วยวิธีที่กำหนดภายหลัง

สถานะล่าสุด: รอผลทดสอบ
หมายเหตุ: ยังไม่เขียนทับ Volume ที่ใช้งานจริง

## 5. ปัญหาที่พบและวิธีตรวจสอบ

### เว็บไซต์เข้าไม่ได้

1. ตรวจสถานะ VM ใน Azure Portal
2. ตรวจ Container ด้วย Docker Compose
3. ตรวจ Logs ของ App และ Nginx
4. ตรวจ /fixflow/health และ NSG ตามอาการ

บันทึก: อาการ / สิ่งที่ตรวจ / ผล / วิธีแก้

## 6. การปิด VM หลังใช้งาน

1. ตรวจว่าไม่มีงานที่ต้องใช้งาน VM ต่อ
2. Stop VM ผ่าน Azure Portal
3. ตรวจสถานะ Stopped (deallocated)
4. ตรวจค่าใช้จ่ายของ Disk และ Resources ที่ยังคงอยู่
