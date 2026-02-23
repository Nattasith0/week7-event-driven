# Event-Driven Architecture (ENGSE207 - Week 7)

โปรเจกต์นี้เป็นตัวอย่างการออกแบบระบบแบบ **Event-Driven Architecture** โดยใช้ **RabbitMQ** เป็น Message Broker สำหรับการสื่อสารระหว่าง Microservices ต่างๆ แบบ Asynchronous เพื่อลดความเหนียวแน่น (Loose Coupling) และเพิ่มความสามารถในการขยายระบบ


---

## 👤 ผู้จัดทำ
**ชื่อ:** ณัฐสิทธิ์ มะโนชัย  
**รหัสนักศึกษา:** 67543210056-7  
**รายวิชา:** ENGSE207 Software Architecture  
**สัปดาห์:** Week 6-7  

---


## โครงสร้างและการทำงานของ Services (Architecture Overview)

ระบบขับเคลื่อนด้วย 6 ส่วนประกอบหลัก ดังนี้:

1. **API Gateway (`api-gateway`)** - พอร์ต `3000`
   - ทำหน้าที่เป็นประตูทางเข้า (Single Entry Point) สำหรับรับ Requests จากผู้ใช้งานและจัดเส้นทาง (Route) ส่งไปยัง Service ที่เหมาะสม

2. **Task Service (`task-service`)** - พอร์ต `3001`
   - จัดการข้อมูลงานทั้งหมดในระบบ (CRUD)
   - ทำหน้าที่เป็น **Event Publisher** (ผู้ส่ง Message) เมื่อมีการสร้าง, แก้ไข, หรือลบรายการงาน ระบบจะทำแพ็กเกจข้อมูลและส่ง Event ไปยัง Message Broker

3. **Notification Service (`notification-service`)** - พอร์ต `3002`
   - ทำหน้าที่เป็น **Event Consumer**
   - รอรับ Event จาก RabbitMQ เพื่อนำไปทำงานเสริม เช่น การจำลองส่งการแจ้งเตือนไปยังผู้ใช้งานว่ามีกิจกรรมใหม่เกิดขึ้น

4. **Audit Service (`audit-service`)** - พอร์ต `3003`
   - ทำหน้าที่เป็น **Event Consumer** อีกตัวหนึ่ง
   - รอรับ Event ที่เกี่ยวกับ Task แล้วบันทึกลง Logs ประวัติการเปลี่ยนแปลง (Audit Data) ว่าใครทำอะไร เมื่อไหร่ เพื่อใช้สำหรับตรวจสอบย้อนหลัง

5. **RabbitMQ Message Broker (`rabbitmq`)** - พอร์ต `15672` (Management UI)
   - ศูนย์กลางในการรับ-ส่งและคิว Events ทำหน้าที่จัดระเบียบ Messages ถ้า Consumer ดับไป Message จะยังคงค้างอยู่ใน Queue รอให้ Consumer ฟื้นกลับมาทำงานต่อ

6. **Database (`db`)**
   - ฐานข้อมูล **PostgreSQL** ใช้สำหรับจัดเก็บข้อมูลหลักที่เกิดจาก Task Service

## การทำงานแบบ Event-Driven (Flow Example)
1. **ผู้ใช้งาน** ส่ง Request สร้าง Task ใหม่ ผ่าน **API Gateway**
2. **API Gateway** ส่งข้อมูล (Forward) ไปให้ **Task Service**
3. **Task Service** ทำการบันทึกข้อมูล Task ลง **PostgreSQL Database** แล้วส่งคำตอบกลับให้ API Gateway
4. ในเวลาเดียวกัน **Task Service** ทำการส่ง (Publish) Event ชื่อ `task.created` ไปที่ **RabbitMQ**
5. **RabbitMQ** กระจาย Event ให้กับบรรดา Service ที่รอรับ (Subscribe) อยู่
6. **Notification Service** รับ Event ไปทำงานจัดการแจ้งเตือน
7. **Audit Service** รับ Event เดียวกันไปแทรกลงประวัติ Audit Log
> **ข้อดี:** ผู้ใช้งานไม่ต้องรอให้ระบบแจ้งเตือนและเก็บ Log ทำงานเสร็จ ก็ได้รับคำตอบกลับตั้งแต่ขั้นตอนที่ 3 ทำให้ระบบตอบสนองได้รวดเร็วมาก

## 🚀 วิธีการติดตั้งและรันโปรเจกต์ (Getting Started)

1. ตรวจสอบให้แน่ใจว่าเครื่องของคุณได้รัน **Docker** เอาไว้แล้ว
2. สร้างไฟล์ `.env` (หากทำหาย สามารถก็อปจากโครงสร้างการตั้งค่าเริ่มต้นได้ หรือใช้ค่า Default จากการตั้งตัวแปรใน `docker-compose.yml` แทน)
3. เปิด Terminal แล้วเข้าไปในโฟลเดอร์นี้เพื่อรันระบบด้วยคำสั่ง:

   ```bash
   docker compose up -d --build
   ```

4. ต้องการดูความเป็นไปและ Logs ว่า Message วิ่งอย่างไร ให้ใช้คำสั่ง:

   ```bash
   docker compose logs -f task-service notification-service audit-service
   ```

## 🌐 การเข้าใช้งาน

หลังจาก Container เริ่มทำงานจนสมบูรณ์แล้ว สามารถเข้าดูกลไกต่างๆ ได้ดังนี้:

- **API Gateway (จุดยิง Request หลัก):** `http://localhost:3000`
- **RabbitMQ Management Dashboard:** `http://localhost:15672` (สามารถดูคิว (Queues) และภาพรวมของ Message Broker ได้)
  - โหมดเริ่มต้นสามารถเข้าสู่ระบบด้วย Username: `guest` และ Password: `guest` (หรือตามที่ระบุในไฟล์ `.env`)

## 🛑 การหยุดกระบวนการ Container (Clean Up)

เมื่อต้องการปิดและเคลียร์การเปิดสแตนด์บาย Container ทั้งหมด:

```bash
docker compose down
```

*(หมายเหตุ: หากต้องการล้างข้อมูลฐานข้อมูลและ RabbitMQ ให้เรียบด้วยให้ต่อท้ายด้วย flag `-v` คือ `docker compose down -v`)*
