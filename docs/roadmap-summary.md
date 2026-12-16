# CloudRes Lab — สรุป Roadmap และขอบเขต Demo App

อ่านและสรุปจาก Notion วันที่ 16 ธันวาคม 2569 (2026-12-16)

## เป้าหมาย

ฝึกวงจรงาน Cloud Infrastructure Engineer: รับ Requirement → ออกแบบ → Deploy → ตรวจสอบ → วิเคราะห์และกู้คืน → สร้างซ้ำ → เก็บหลักฐาน Portfolio ใช้ Demo App เป็นบริการสำหรับทดลอง เริ่มในเครื่องก่อนขึ้น Microsoft Azure

## Roadmap 12 ขั้น

| ขั้น | งานหลัก | หลักฐานที่ต้องได้ |
| --- | --- | --- |
| 01 | Requirement และ Architecture | ขอบเขต MVP, Request Flow, พอร์ต, เกณฑ์ผ่าน และเป้าหมายเวลาตรวจพบ/กู้คืน |
| 02 | รัน Demo App เดิม | ผลทดสอบจริง: หน้าเว็บและ `/health` ได้ 200, path ที่ไม่มีได้ 404, `npm test` ผ่าน |
| 03 | ทำ App container | Dockerfile, build image ซ้ำได้, ตรวจพอร์ตและ logs และเข้าถึงแอปจาก host ได้ |
| 04 | ต่อ Nginx และ Docker Compose | Browser → Nginx → App ทำงาน และตรวจ `/health` ผ่าน proxy ได้ |
| 05 | ทำ Local Monitoring และ Alert | Probe ตรวจเส้นทางเดียวกับผู้ใช้ และผู้รับได้รับ notification จริง |
| 06 | ทดลอง Incident และ Recovery | หยุด App, ตรวจ logs, รับ alert, กู้บริการ และบันทึกเวลาที่วัดจริง |
| 07 | ตรวจความพร้อม Azure และงบ | Subscription, สิทธิ์, เครดิต/Billing, region/SKU, ต้นทุน และแผน cleanup พร้อม |
| 08 | Deploy บน Azure | Linux VM, network/access rules และ HTTPS พร้อมผลทดสอบเว็บและ health |
| 09 | ทำ Terraform และ cloud-init | Plan ตรงความต้องการ สร้างซ้ำได้ และจัดการ state/secrets รวมถึงทรัพยากรเดิม |
| 10 | ทำ Azure Monitoring และ Alerting | Metrics, logs, dashboard และหลักฐานตรวจพบ/แจ้งเตือนเมื่อ App หยุด |
| 11 | ทำ Maintenance, Backup และ Restore | Runbook และผล restore/redeploy ที่ตรวจแล้วว่าใช้บริการได้ |
| 12 | ทดลอง Failure และสรุป Portfolio | Incident report, สาเหตุ, เวลาตรวจพบ/กู้คืน, ค่าใช้จ่าย และผล cleanup |

ขั้น 01–06 ทำในเครื่อง; ขั้น 07 ตรวจบัญชีและต้นทุนได้โดยยังไม่สร้าง resource รอบที่วางแผนไว้วันที่ 16 ธ.ค. เน้น Local Lab และตรวจความพร้อม Azure ก่อนเริ่มขั้น 08

จุดตรวจสำคัญ: ต้องพิสูจน์การแจ้งเตือนและกู้คืนจริงก่อนนับว่าผ่านขั้น 05–06; ก่อนขึ้น Azure ต้องพร้อมทั้งบัญชี สิทธิ์ งบ และ cleanup การมีไฟล์ config หรือ container running ยังไม่พอเป็นหลักฐานว่าบริการทำงานครบ

เป้าหมายตัวอย่างในแผนคือ ตรวจพบภายใน 90 วินาที และกลับมาใช้ได้ภายใน 3 นาทีหลังเริ่มกู้ เป็นค่าตัวอย่างที่เจ้าของต้องกำหนดเอง ไม่ใช่ผลที่วัดได้แล้ว

## สาระจาก Step 1 — Infrastructure Design และ Requirement

- **สถานการณ์และผู้เกี่ยวข้อง:** บริษัทสมมติต้องการให้ผู้ใช้เข้าถึงบริการได้ โดยเจ้าของ Lab รับบท Cloud Infrastructure Engineer ดูแลการ Deploy, Monitoring และ Recovery
- **Functional Requirements:** เข้าถึงแอปได้, ตรวจสถานะบริการ/Server, รับ alert, สร้าง infrastructure ซ้ำ และกู้คืนตามขั้นตอนได้
- **Non-Functional Requirements:** จำกัดสิทธิ์, ตรวจ Availability, มี metrics/logs, ดูแลรักษาและสร้างซ้ำได้, ควบคุมต้นทุน และทดสอบ Recovery
- **MVP ที่เสนอ:** Linux Server, Demo App, Docker/Nginx, network/security, Terraform AzureRM, alert และ failure exercise อย่างน้อยหนึ่งเหตุการณ์ พร้อมเอกสาร
- **งานออกแบบที่ต้องทำ:** Requirement, Architecture Diagram, IP/Subnet Plan, Network Traffic Flow, Security/IAM/Server Access Plan, Cost Estimate และ Cleanup Plan
- **งบและเวลาในบันทึก:** งบเป้าหมายรวม 500 บาทแทนตัวเลขเก่า 300 บาท; กรอบเวลา 2 สัปดาห์ ส่วนชั่วโมงทำงานและเกณฑ์เชิงปริมาณอื่นต้องกำหนดเพิ่ม
- **ข้อมูลเดิม:** Azure Education เคยแสดงเครดิต $0 และ Subscription เคย Disabled; เครื่องและ Docker เคยตรวจพร้อมเมื่อ 22 พ.ย. 2569 ข้อมูลเหล่านี้ต้องตรวจใหม่หากนำไปใช้งาน ไม่ใช่ผลตรวจปัจจุบัน
- **ส่วนขยาย:** Database, HA, Kubernetes, OpenStack, self-healing และ CI/CD ไว้หลัง MVP

## การตัดสินใจ: Demo Application

แนวคิดเดิมคือหน้า “Cloud Lab is running” ต่อมามีตัวอย่างสถานการณ์ **FixFlow — เว็บบริการซ่อมคอมพิวเตอร์** และเจ้าของอนุญาตให้พัฒนาต่อจากโค้ดเดิมในรอบนี้

สิ่งที่ส่งมอบฝั่งแอป:

- เว็บหน้าเดียวภาษาไทย มีชื่อ FixFlow, บริการตรวจเช็กเครื่อง/ลงระบบ/อัปเกรด และช่องทางติดต่อผ่านลิงก์ภายนอก
- ข้อมูลตัวอย่างอยู่ในแอป ไม่ต้องมี Database, สมาชิก หรือระบบรับงานซ่อม
- ใช้ Node.js เดิม: `GET /`, `GET /styles.css`, `GET /health`; รับพอร์ตจาก `PORT` ค่าเริ่มต้น 3000
- `/health` ตอบ HTTP 200 และ `{"status":"ok"}` เมื่อแอปตอบคำขอได้ ไม่ได้บอกสถานะร้าน ลิงก์ติดต่อ หรือสุขภาพของ infrastructure ทั้งหมด
- README ระบุการรัน, ทดสอบ, environment variables และการอ่าน logs; ช่องทางติดต่อเป็นตัวอย่างจนกว่าจะมีปลายทางจริง

## ขอบเขตความรับผิดชอบรอบนี้

**ผู้ช่วย:** สรุปแผนลง Markdown, พัฒนาหน้า Demo App ต่อจากของเดิม, ปรับเอกสารแอป และตรวจสอบการทำงานของแอป

**เจ้าของโปรเจกต์:** ออกแบบและลงมือทำ Docker, Compose, Nginx, Network/Security, Monitoring/Alerting, Incident/Recovery, Azure, Terraform, ค่าใช้จ่าย และ cleanup ตาม Roadmap

เอกสารนี้สรุปแผนและขอบเขตงาน ไม่ได้ยืนยันว่าขั้น Infrastructure สำเร็จแล้ว หน้าเว็บร้านและข้อมูลบริการเป็นสถานการณ์สมมติสำหรับ Lab

## ผลส่งมอบฝั่งแอป — 16 ธันวาคม 2569

- พัฒนาหน้าเดิมเป็น FixFlow ภาษาไทย มีบริการ 3 กลุ่ม ขั้นตอนบริการ FAQ และลิงก์ติดต่อที่ระบุชัดว่าเป็นตัวอย่าง
- คง Node.js server และ HTTP endpoints เดิม; เพิ่มรายละเอียดการส่งต่อแอปใน README
- `npm test` ผ่าน 7 รายการบน Node.js v22.23.4 ครอบคลุมหน้าเว็บ/CSS, health JSON, HEAD, 404, 405 และค่า PORT ที่ไม่ถูกต้อง
- ตรวจด้วย Firefox ที่ความกว้าง 1440, 768, 390 และ 320 พิกเซล: ไม่มีหน้าล้นแนวนอน ลิงก์ภายในมีปลายทางครบ ใช้ Tab/Enter กับ skip link และ FAQ ได้
- ผลเหล่านี้เป็นการตรวจแอปโดยตรงในเครื่อง ไม่ใช่ผลทดสอบผ่าน Nginx, container, ระบบแจ้งเตือน หรือ Azure

## แหล่งอ้างอิง

- [CloudRes Lab — แนวทางพัฒนา 12 ขั้นและ Roadmap | Local → Azure](https://app.notion.com/p/436ecdb194c08145817bd6308ad9bd9e) — แผนวันที่ 14 ธ.ค. และคู่มือลงมือวันที่ 16 ธ.ค. 2569
- [Step 1 — Infrastructure Design และ Requirement](https://app.notion.com/p/420ecdb194c08100be95fea5e4a3b0b0) — Requirement, ข้อสรุป, การตัดสินใจ Demo Application และ checkpoint เดิม
- คำสั่งเจ้าของโปรเจกต์ในรอบวันที่ 16 ธ.ค. 2569: ให้ผู้ช่วยทำ Demo App และให้เจ้าของทำงาน Cloud เอง
