# CloudRes Lab — บันทึกการทำงานและการเรียนรู้

รวบรวมข้อมูลครั้งแรก: 21 ธันวาคม 2569 (2026-12-21) · เขตเวลาสำหรับบันทึกใหม่: Asia/Bangkok (UTC+7)

ไฟล์นี้ใช้ติดตามว่าเจ้าของโปรเจกต์ทำอะไร ได้ผลอย่างไร พบปัญหาอะไร และต้องทำอะไรต่อ โดยเริ่มจาก Notion หน้า **สรุปงาน step 1** แล้วตรวจเทียบกับเอกสารที่เกี่ยวข้องและไฟล์ใน repository บันทึกย้อนหลังใช้วันที่ตามแหล่งข้อมูล ไม่ใช่วันที่สร้างไฟล์นี้

## วิธีอ่านและบันทึกต่อ

- **มีหลักฐานในบันทึก:** Notion อธิบายผลคำสั่งหรือภาพที่เก็บไว้ การรวบรวมครั้งนี้อ่านเนื้อหาในหน้า ไม่ได้ตรวจภาพต้นฉบับหรือทดสอบระบบซ้ำ
- **เจ้าของแจ้งว่าทำแล้ว:** เก็บเป็นความก้าวหน้า แต่ยังมีรายละเอียดหรือหลักฐานที่ต้องยืนยัน
- **พบไฟล์ใน repository:** ยืนยันได้ว่ามี configuration/code ไม่ได้ยืนยันว่าระบบกำลังทำงาน
- **รอตรวจ / วางแผน:** ยังไม่ถือว่าทำสำเร็จ งานที่ผู้ช่วยส่งมอบแยกจากงาน Infrastructure ที่เจ้าของลงมือทำ

เพิ่มบันทึกใหม่ท้ายส่วนประวัติ โดยใช้แม่แบบท้ายไฟล์ ระบุวันที่ลงมือและลิงก์หลักฐาน เมื่อได้ผลตรวจใหม่ให้เพิ่มรายการพร้อมอ้างรายการเดิม เพื่อเก็บเหตุผลและประวัติการเปลี่ยนแปลง

## สถานะรวม ณ 21 ธันวาคม 2569

| ขั้น | งาน | สถานะจากข้อมูลที่เก็บไว้ | สิ่งที่ยังต้องยืนยัน |
| --- | --- | --- | --- |
| 01 | Requirement และ Architecture | ยืนยันขอบเขต Local/Public และเกณฑ์ตรวจแล้ว [N1] | ผลติดตั้งและผลตรวจแยกตามขั้น |
| 02 | รัน Demo App ในเครื่อง | เจ้าของแจ้งว่าเสร็จ 16 ธ.ค. และเข้า `/health` ได้ [N1] | HTTP status/body และผลทดสอบรอบที่เจ้าของรัน |
| 03 | App Container | เจ้าของแจ้งว่าเสร็จ 16 ธ.ค.; ปัจจุบันพบ Dockerfile [N1, R1] | ผล build/run และ health ของรอบนั้น |
| 04 | Nginx + Compose | เจ้าของแจ้งว่าเสร็จ 16 ธ.ค.; พบ Compose และ Nginx config [N1, R1] | ผลตรวจ config/พอร์ต/CSS ของรอบนั้น; มีผลเว็บ/health ผ่าน Nginx ในเหตุการณ์ 21 ธ.ค. |
| 05 | Local Monitoring + Alert | เจ้าของแจ้งว่าเสร็จ 21 ธ.ค.; มีบันทึก Kuma และ Telegram Down/Up [N1] | เก็บ configuration/test notification ให้ครบกับเวอร์ชันที่ใช้ |
| 06 | Incident และ Recovery | มีบันทึก App หยุด, HTTP 502, Down/Up และกลับมา HTTP 200 [N1] | เวลาเริ่มเหตุ/เริ่มกู้ และ Up ต่อเนื่อง 2 รอบ; ยังตัดสินเกณฑ์เวลาไม่ได้ |
| 07 | Azure Readiness และงบ | ตรวจบัญชี เครดิต quota และเลือก VM; ยังมีงานต้นทุนค้าง [N1, N4] | Billing scope, ราคา Southeast Asia รวมทุกส่วน และ Budget Alert |
| 08 | Azure Public Deployment | มีบันทึก containers บน VM; เจ้าของแจ้ง SSH/TLS/Public access สำเร็จ [N1] | ผลตรวจ redirect, TLS, CSS, health, NSG, Kuma และ renewal ให้ครบ |
| 09–12 | Terraform, Azure Monitoring, Maintenance/Restore และ Portfolio | อยู่ใน Roadmap [N4] | ยังไม่มีหลักฐานสำเร็จจากชุดข้อมูลที่รวบรวมครั้งนี้ |

## ประวัติการทำงาน

### 2026-11-22 — เตรียมเครื่องและตั้งต้นโปรเจกต์

**งานของเจ้าของ:** เลือก Microsoft Azure และชื่อ CloudRes Lab; เลือก Demo App แบบหน้าแสดงสถานะ; แจ้งว่าสร้าง repository และเชื่อม GitHub แล้ว ร่วมกำหนดงานให้ผู้ช่วยสร้างแอป/README โดยเก็บงาน Docker, Infrastructure, Monitoring และ Terraform ไว้ลงมือเอง [N2]

**ผลที่บันทึกไว้:** Checkpoint ตรวจ Fedora Linux 44, CPU i5-13420H, RAM ประมาณ 15 GiB, พื้นที่ว่างประมาณ 360 GiB; Git, Docker CLI/Compose และ curl พร้อม; ติดต่อ Docker daemon ได้โดยไม่ใช้ sudo และยังไม่มี container ทำงานขณะตรวจ ผลนี้เป็นสถานะวันที่ 22 พ.ย. [N2]

**หลักฐานใน Git:** `ee12d23` ตั้งต้น repository, `cb77282` เพิ่มโครงโปรเจกต์ และ `f7bac4e` merge PR #1 วันที่ 22 พ.ย. [R2]

**เรื่องที่ยังไม่พร้อม ณ วันนั้น:** ยังไม่พบ Terraform/Azure CLI; บันทึก Azure เดิมเคยแสดงเครดิต $0 และ Subscription Disabled เป็นข้อมูลประวัติ ซึ่งมีผลตรวจบัญชีใหม่ในวันที่ 21 ธ.ค. [N2, N1]

### 2026-12-16 — รับมอบ FixFlow และลงมือ Docker/Nginx

**งานที่ผู้ช่วยส่งมอบ:** เปลี่ยน Demo เดิมเป็น FixFlow เว็บร้านซ่อมคอมพิวเตอร์สมมติภาษาไทย มีบริการ ขั้นตอน FAQ และลิงก์ติดต่อแบบตัวอย่าง; จัดทำ README และ `docs/roadmap-summary.md` ใช้ Node.js เดิม ไม่มี Database หรือระบบรับงานซ่อม [N3]

**ผลตรวจแอปที่เคยบันทึก:** Node.js v22.23.4, `npm test` ผ่าน 7 รายการ; ตรวจ Firefox ที่ 1440/768/390/320 พิกเซล รวมการใช้คีย์บอร์ด ผลนี้เป็นการตรวจแอปโดยตรงในรอบส่งมอบ ไม่ใช่ผลทดสอบ Infrastructure หรือการทดสอบใหม่ในวันที่สร้างไฟล์นี้ [N3]

**งานที่เจ้าของแจ้งว่าทำแล้ว:** [N1]

1. Step 02: รันแอปและเข้าถึง `http://localhost:3000/health` ได้
2. Step 03: ทำ App container เสร็จ; ขอบเขตที่บันทึกคือ Dockerfile, `.dockerignore`, build/run และ health จาก host โดยใช้พอร์ตทดลอง `127.0.0.1:3001:3000`
3. Step 04: ต่อ Nginx กับ App ผ่าน Compose เสร็จ; Local ใช้ `127.0.0.1:8080:80` และส่งต่อไป `app:3000`

**หลักฐานใน Git:** `4dbc53d` เพิ่ม Demo App และ `57bffe9` เพิ่มงาน Docker วันที่ 16 ธ.ค.; มี merge commits `8ae57f1` และ `0acf7b8` ในวันเดียวกัน [R2]

**ช่องว่างหลักฐาน:** หน้า Notion ยังไม่ได้แนบผล build/run, status/body และ logs ของเจ้าของในรอบ Step 02–04 ครบ รายการที่ Notion เคยระบุว่ายังไม่พบ Dockerfile บน main เป็นข้อสังเกตในอดีต; checkout ที่ตรวจวันที่ 21 ธ.ค. มีไฟล์นี้แล้ว [N1, R1]

### 2026-12-21 — ตั้ง Local Monitoring และ Telegram Alert

**สิ่งที่ลงมือ:** ใช้ Uptime Kuma ผ่าน `http://localhost:3002`; Monitor ชื่อ `FixFlow Local Health` ตรวจ `http://nginx/health` บน Compose network ด้วย JSON query `status` เท่ากับ `ok` ทุก 30 วินาที และใช้ Telegram ช่องทาง `CloudRes Alerts` [N1]

**ผลที่บันทึกไว้:** เจ้าของแจ้ง Step 05 เสร็จ; บันทึกเหตุการณ์ถัดมามีทั้ง Monitor Up/Down และข้อความ Telegram Up/Down [N1]

**สิ่งที่เรียนรู้:** การเรียก health ผ่าน Nginx ตรวจเส้นทาง Proxy → App; Monitor อยู่เครื่องเดียวกับแอปจึงมีข้อจำกัดเมื่อเครื่องทั้งเครื่องดับ และยังไม่พิสูจน์เส้นทางเข้าจากอินเทอร์เน็ต [N1]

### 2026-12-21 — จำลอง App หยุดและกู้คืน (Step 06)

**การลงมือ:** ใช้ `docker compose stop app` โดยปล่อย Nginx และ Monitor ทำงาน ตรวจ health ผ่าน Nginx จากนั้นใช้ `docker compose start app` เพื่อกู้บริการ [N1]

| เวลาที่บันทึก | สิ่งที่เกิดขึ้น / หลักฐานตามข้อความใน Notion |
| --- | --- |
| 14:37:53 | Uptime Kuma แสดง Up ก่อนเหตุ |
| ไม่ทราบเวลาที่แน่นอน | Terminal แสดงคำสั่งหยุด App และ container Stopped; เวลา prompt ไม่ยืนยันเวลากดคำสั่ง |
| 14:43:23 | Kuma แสดง Down; Telegram แจ้ง Down เวลา 14:43 พร้อม `timeout of 10000ms exceeded` |
| 14:46:46 UTC+7 | Health ผ่าน Nginx ได้ HTTP 502; แปลงจาก HTTP Date 07:46:46 GMT |
| ไม่ทราบเวลาที่แน่นอน | Terminal แสดงคำสั่งเริ่ม App สำเร็จ; ยังไม่มีเวลาเริ่มกู้เป็นวินาที |
| 14:49:53 | Kuma แสดง Up; Telegram แจ้ง Up เวลา 14:49 |
| 14:50:02 UTC+7 | `/health` ผ่าน Nginx ได้ HTTP 200 และ `{"status":"ok"}` |
| 14:50:08 UTC+7 | หน้า `/` ผ่าน Nginx ได้ HTTP 200 และ HTML |

**ข้อจำกัดเวลา:** ภาพ Kuma/Telegram ไม่ได้ยืนยัน timezone; เวลา Telegram ละเอียดเป็นนาที ส่วนเวลาจาก HTTP Date แปลงเป็น UTC+7 ตามบันทึก Notion จึงไม่ใช้เวลาเหล่านี้คำนวณข้ามระบบเพื่อสรุปเกณฑ์โดยไม่มีข้อมูลเพิ่ม [N1]

**ผล:** มีหลักฐานตามบันทึกว่าแจ้ง Down/Up และกู้เว็บ/health กลับได้ ช่วงสถานะ Down → Up ใน Kuma คือ 6 นาที 30 วินาที ซึ่งยังไม่ใช่ downtime ทั้งหมดหรือเวลาเริ่มกู้ → ยืนยันสำเร็จ [N1]

**เกณฑ์ที่ตกลง:** ตรวจพบ ≤ 90 วินาที, รับข้อความ ≤ 120 วินาทีหลังเริ่มเหตุ, กู้คืน ≤ 5 นาทีหลังเริ่มลงมือ และยืนยันเว็บ/health พร้อม Monitor Up ต่อเนื่อง 2 รอบ ยังขาดเวลาเริ่มเหตุ/เริ่มกู้และ heartbeat สองรอบ จึงยังไม่ปิด Step 06 ว่าผ่านเกณฑ์เวลา [N1]

**ตำแหน่งหลักฐาน:** [สรุปงาน step 1](https://app.notion.com/p/438ecdb194c080a585f9c755be1cf08f) หัวข้อ “Incident Report — ทดสอบหยุด App | 21 ธันวาคม 2569” มีภาพ Terminal, Kuma timeline และ Telegram; ภาพยังอยู่ใน Notion ไม่ได้คัดลอกมาใน repository

### 2026-12-21 — ตรวจบัญชี Azure, quota และต้นทุน (Step 07)

**สิ่งที่ลงมือและผลตามบันทึก:** สลับบัญชี/Directory จนพบ Azure for Students สถานะ Active และสิทธิ์ Owner; ภาพ Education Overview แสดงเครดิต $100/$100 หมดอายุ 22 พฤศจิกายน 2570 และ December costs $0.00 ณ เวลาตรวจ เป็น snapshot ก่อนใช้งาน ไม่ใช่ยอดคงเหลือปัจจุบัน [N1]

**การประมาณราคา:** ทดลอง Calculator ใน Taiwan North ได้ $7.83 ตามสมมติฐาน VM 72 ชั่วโมง, IP 340 ชั่วโมง, Standard SSD E4 32 GiB เต็มเดือน, transactions และ egress 10 GB ต่อมาเปลี่ยนเป็น Southeast Asia จึงต้องคำนวณใหม่; หน้า Review แสดง Compute $0.0528/ชั่วโมง หรือประมาณ $3.80 สำหรับ 72 ชั่วโมง โดยยังไม่รวมส่วนอื่น ตัวเลขทั้งหมดเป็นประวัติการประเมินวันที่ 21 ธ.ค. [N1, N4]

**Configuration ที่เลือกตามหน้า Review:** `cloudres-vm` ใน `cloudres-lab-rg`, Southeast Asia, Standard B2ls_v2 (2 vCPU / RAM 4 GiB), Ubuntu Server 24.04 LTS, Standard SSD LRS, SSH key, VNet/subnet/NSG และ Auto-shutdown 23:00 เวลาไทย; ขนาด OS disk ที่สร้างจริงยังรอตรวจ [N1, N4]

**Quota เวลา 16:45 ตามภาพที่อธิบายใน Notion:** Total Regional vCPUs ใช้ 2/6; Standard Bsv2 Family ใช้ 2/10 เจ้าของพบ VM เดิมแล้วจึงไปต่อโดยไม่สร้างซ้ำ ข้อมูล quota ไม่ได้ยืนยัน capacity หรือผล Deployment [N1]

**งานค้าง:** ตรวจ Billing scope เทียบกับหน้า Sponsorship ที่เคยแจ้ง no active Sponsorship, ราคา Region ใหม่รวม disk/IP/traffic/monitoring และงบ 500 บาท ตั้ง Budget Alert 50/80/100% ตามผู้รับจริง; แผน deallocate/cleanup มีแล้วแต่ยังไม่ใช่ผลว่าหยุดหรือลบทรัพยากรแล้ว [N1]

### 2026-12-21 — นำ FixFlow ขึ้น Azure และแก้ปัญหา Public access (Step 08)

**งานที่ทำตามบันทึก Notion:** [N1]

1. ใช้ `cloudres-vm` ที่มีอยู่ เจ้าของแจ้ง SSH เข้าได้ ติดตั้ง Docker Engine/Compose และ Git แล้วนำ CloudRes-Lab ไปทำงานบน VM
2. ฝึก NSG สำหรับ SSH 22, HTTP 80 และ HTTPS 443; พบ SSH rule เดิม Source Any และแก้การเข้าถึง โดยตั้งใจจำกัด SSH เป็น IP ผู้ดูแล `/32` หลังมีปัญหา SSH เจ้าของแจ้งว่าเข้ากลับได้ แต่ยังไม่มีหลักฐาน rules สุดท้าย
3. ตั้ง DNS name label บน Static Public IP (ภาพเวลา 17:12); ภาพ Terminal เวลา 18:00 ตามบันทึกแสดง image `fixflow:lab` Built และ `app`, `nginx`, `kuma` Healthy รวมถึง Certbot resolve ชื่อไป VM ได้
4. ทดลองแยก `compose.public.yaml` และ `nginx/public.conf` จาก Local config เพื่อเตรียม HTTP-01, TLS และ `/fixflow/`; แก้ปัญหา override file ไม่พบและ port 80 connection refused
5. เจ้าของแจ้ง HTTP 404 ตาม bootstrap และขอ TLS Certificate สำเร็จ ต่อมาแจ้งว่าเข้าเว็บจากภายนอกได้แล้ว เป็น Public Deployment milestone ตามคำรายงาน ยังรอผลตรวจครบชุด
6. ฝึก SSH local forwarding จาก `localhost:13002` ไป VM `localhost:3002` เพื่อเข้าถึง Kuma; ยังไม่มีผลยืนยัน Dashboard/Monitor บน Azure สำเร็จ

**สถานะ:** มีความก้าวหน้าถึง Public access ตามที่เจ้าของแจ้ง แต่ยังไม่ยืนยัน Step 08 ผ่านทุกเกณฑ์ ไม่ได้ตรวจ VM หรือ Public URL โดยตรงในการจัดทำ log ครั้งนี้ [N1]

### 2026-12-21 — รวบรวมประวัติลง Markdown (รอบนี้)

**งานของผู้ช่วย:** ค้นหาและอ่าน Notion 5 หน้าที่ระบุในแหล่งอ้างอิง ตรวจไฟล์ Local และ Git history แล้วสร้าง `docs/work-log.md` เพื่อให้เจ้าของติดตามงานและเติมหลักฐานต่อได้

**ผลตรวจ Local:** checkout อยู่ที่ commit `3e5f922` ซึ่งเพิ่ม Kuma ใน Compose วันที่ 21 ธ.ค. พบ `Dockerfile`, `.dockerignore`, `compose.yaml`, `nginx/default.conf`, source แอป และ tests; Compose publish Nginx ที่ loopback 8080 และ Kuma ที่ loopback 3002 โดย App ไม่มี host port [R1, R2]

**ความต่างระหว่างข้อมูลที่เก็บไว้:** README และ roadmap-summary ยังอธิบายขอบเขตส่งมอบแอปเดิม ขณะที่ Notion มีความก้าวหน้าหลังจากนั้น และ checkout มี Local Docker/Compose แล้ว ส่วน `compose.public.yaml` และ `nginx/public.conf` ที่กล่าวถึงในการทำงานบน VM ยังไม่พบใน checkout นี้ จึงยังเทียบ Public configuration กับ Local ไม่ได้ [N1, R1]

## ปัญหาที่พบและบทเรียนที่ควรเก็บ

| ปัญหา | วิธีตรวจ / ผลที่บันทึก |
| --- | --- |
| หยุด App แล้ว Nginx ตอบ 502 | ตรวจ upstream และสถานะ App; เริ่ม App แล้วเว็บ/health กลับมา 200 |
| Telegram แจ้ง timeout | แปลว่า probe รอเกินกำหนด; ต้องดู logs เพิ่มก่อนสรุปสาเหตุระดับ App/Proxy/Network |
| หา Subscription ไม่เจอ | ตรวจ Directory, Subscription และ Education/Billing แยกกัน |
| SSH เข้าไม่ได้หลังแก้ NSG | ตรวจ source IP ของผู้ดูแล, rule, VM, username/key; เจ้าของแจ้งว่าเข้าได้อีกครั้ง แต่สาเหตุแน่ชัดยังไม่มี log |
| Certbot connection refused | ตรวจ listener, published ports, NSG และ config; container Healthy ยังไม่ยืนยัน Public endpoint |
| Compose override file ไม่พบ | ตรวจ working directory และตำแหน่งไฟล์; ตำแหน่งผิดจริงยังไม่ได้ยืนยัน |
| Root 404 ระหว่าง bootstrap | เป็นพฤติกรรมที่ตั้งใจได้; ต้องตรวจ ACME challenge path แยกจาก root |
| SSH tunnel ไม่มี shell | `-N` ใช้ forwarding โดยไม่มี remote shell; ต้องเปิด Browser ที่ local forwarded port |
| ปิด Terminal แล้วคิดว่า VM หยุด | เก็บเป็นหัวข้อทบทวน lifecycle: SSH session, container และ VM เป็นคนละส่วน; ตรวจสถานะ deallocated และค่าใช้จ่ายจริงแยกกัน |

แหล่งข้อมูลของตาราง: Daily Learning Log ใน [N1] เป็นบทเรียนจากบันทึกเดิม ไม่ใช่ผลทดลองเพิ่มรอบนี้

## งานที่ต้องติดตามต่อ

- [ ] Step 06: เก็บเวลาเริ่มเหตุ/ตรวจพบ/รับแจ้ง/เริ่มกู้/ยืนยันกลับปกติ และ heartbeat Up 2 รอบ เพื่อเทียบเป้าหมายเดิม
- [ ] Step 07: ยืนยัน Billing scope, ประมาณการ Southeast Asia ทั้งหมด, Budget Alert และยอดใช้จริงเทียบงบ 500 บาท
- [ ] Step 08: เก็บ URL และผล HTTP redirect, HTTPS, `/fixflow/`, CSS, `/fixflow/health` JSON ok, certificate และ commit ที่ทดสอบ
- [ ] ตรวจ NSG และ port bindings สุดท้าย: SSH เฉพาะ IP ผู้ดูแล, Public 80/443 และไม่เปิด App/Kuma/Local port สู่ Internet
- [ ] ยืนยัน Kuma บน Azure ผ่าน SSH tunnel พร้อมผล Monitor; แยก internal probe กับ Public probe
- [ ] ตรวจ certificate renewal/dry-run และ reload Nginx รวมถึงพฤติกรรมหลัง VM/containers เริ่มใหม่และข้อมูล Kuma
- [ ] บันทึกการหยุด VM/cleanup และค่าใช้จ่ายหลังเลิกทดลองให้มีหลักฐานจริง
- [ ] เก็บ Public configuration ที่ใช้งานจริงกลับเข้า version control โดยตรวจไม่ให้มี secrets
- [ ] ทบทวน Dockerfile, `.dockerignore`, Compose; Azure VM/NSG/Linux/SSH; Nginx prefix/override; TLS/renewal; monitoring/tunnel และ VM billing ตาม learning backlog [N5]
- [ ] เมื่อยืนยัน Public deployment ครบแล้ว จึงไป Step 09 Terraform/cloud-init และ Step 10–12 ตาม Roadmap; Zabbix ยังเป็นแผนต่อยอด [N4]

## แม่แบบเพิ่มบันทึกครั้งถัดไป

```markdown
### YYYY-MM-DD — ชื่องาน / Step __

- ผู้ลงมือ: เจ้าของโปรเจกต์ / ผู้ช่วย
- เป้าหมาย:
- สภาพแวดล้อมและ commit:
- สิ่งที่ทำ / คำสั่งสำคัญ:
- ผลจริง: ระบุ status/body/เวลา หรือผลที่สังเกตได้
- ปัญหาและวิธีแก้:
- หลักฐาน: ลิงก์ภาพ, output, commit หรือ Notion
- สถานะ: มีหลักฐาน / เจ้าของแจ้งว่าทำแล้ว / รอตรวจ / วางแผน
- เกณฑ์ที่ผ่านและสิ่งที่ยังขาด:
- สิ่งที่เรียนรู้ / ยังสงสัย:
- งานถัดไป:
```

สำหรับ Incident เพิ่มเวลาพร้อม timezone: เริ่มเหตุ → Monitor Down → รับข้อความ → เริ่มกู้ → เว็บ/health ผ่าน → Monitor Up ครบ 2 รอบ แล้วคำนวณ detection, notification, recovery และเวลาหยุดรวมแยกกัน ไม่ใช้เวลา prompt แทนเวลาเริ่มเหตุ

## แหล่งอ้างอิงและข้อมูลที่ค้นพบ

อ่าน Notion วันที่ 21 ธันวาคม 2569 โดยใช้ [N1] เป็นหลักเมื่อข้อมูลสถานะต่างจากหน้าวางแผนเก่า ตัวเลขราคา/เครดิตเป็นข้อมูลในบันทึก ไม่ได้ตรวจบัญชีหรือราคาใหม่ในรอบนี้

| รหัส | แหล่งข้อมูล | ใช้ประกอบเรื่อง |
| --- | --- | --- |
| N1 | [สรุปงาน step 1](https://app.notion.com/p/438ecdb194c080a585f9c755be1cf08f) | สถานะ Step 01–08, Daily Learning Log 21 ธ.ค., Incident Report และงานค้าง; หน้าแก้ไขล่าสุด 21 ธ.ค. |
| N2 | [Step 1 — Infrastructure Design และ Requirement](https://app.notion.com/p/420ecdb194c08100be95fea5e4a3b0b0) | Requirement, Checkpoint และไดอารี่ 22 พ.ย. |
| N3 | [ความคืบหน้าปัจจุบัน — FixFlow Demo App — 16 ธ.ค. 2569](https://app.notion.com/p/438ecdb194c0811d957ee39e16ad25da) | งานส่งมอบแอป, ผลทดสอบเดิม และการแบ่งความรับผิดชอบ |
| N4 | [CloudRes Lab — แนวทางพัฒนา 12 ขั้นและ Roadmap](https://app.notion.com/p/436ecdb194c08145817bd6308ad9bd9e) | ลำดับงาน, ประวัติ Calculator/VM Review และแผน Zabbix |
| N5 | [Domain Knowledge — CloudRes Lab — แผนหัวข้อและลำดับเริ่ม](https://app.notion.com/p/434ecdb194c08116813ecd59c51275f4) | Learning backlog จาก Step 08 และแบบฝึกตรวจความเข้าใจ |
| R1 | [README](../README.md), [Roadmap summary](roadmap-summary.md), [Dockerfile](../Dockerfile), [Compose](../compose.yaml), [Nginx Local](../nginx/default.conf) | เอกสารและ configuration ที่พบใน checkout ขณะรวบรวม |
| R2 | Git history ใน checkout (`git log`; HEAD `3e5f922`) | วันที่/commit ของโครงโปรเจกต์, Demo App, Docker และ Kuma; ไม่ใช้ commit เป็นหลักฐานว่า deployment ผ่าน |

ค้นพบหัวข้อที่เก็บอยู่แล้วใน Notion ได้แก่ Daily Learning Log, Incident Report, Azure readiness/cost, Public Deployment และ Learning Backlog จึงรวมเป็นประวัติเดียวในไฟล์นี้ โดยยังลิงก์กลับไปอ่านรายละเอียดและภาพต้นทางได้
