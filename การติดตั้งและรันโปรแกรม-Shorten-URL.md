
### 1. ติดตั้งเครื่องมือที่จำเป็น (Install Required Tools)

ก่อนเริ่มต้น โปรดตรวจสอบว่าเครื่องของคุณมีเครื่องมือต่อไปนี้แล้ว

- [Docker](https://www.docker.com/products/docker-desktop/)

- [Docker Compose](https://docs.docker.com/compose/install/)

- [Git](https://git-scm.com/downloads)

ตรวจสอบเวอร์ชันด้วยคำสั่ง:
```
docker --version
docker compose version
git --version
```

***

### 2. การ Clone Project
เปิด Command Prompt (Windows) หรือ Terminal (Mac/Linux) แล้วรันคำสั่ง:
```
git clone https://github.com/khamteerapat/shortener-url.git
```
หลังจาก Clone เสร็จ ให้เข้าไปยังโฟลเดอร์โปรเจ็กต์:
```
cd ./<path>/shortener-url
```
***
### 3. การรันโปรแกรมด้วย Docker Compose
ภายในโฟลเดอร์โปรเจ็กต์ เปิดโปรแกรม Docker Desktop และ รันคำสั่ง:
```
docker compose up -d
```
เมื่อต้องการหยุดโปรแกรม:
```
docker compose down
```
** หากใช้เป็น Docker Desktop สามารถ monitor สถานะและสั่งหยุด container ได้ผ่าน GUI **
***
### 4. ทดสอบการทำงาน
หลังจากรันสำเร็จ สามารถไปสู่เนื้อหาต่อไปของการใช้งานโปรเจ็กต์ได้เลย
