### เอกสาร

ลิงก์เอกสารออนไลน์
[Postman Documentation - Shorten URL API](https://documenter.getpostman.com/view/14101300/2sB3Wttew2])

หรือ

Postman Collections ได้ที่ path ดังกล่าวใน repository
/sources/ShortenURL.postman_collection.json

***

### วิธีนำเข้า Postman Collection

1. เปิดโปรแกรม Postman.
2. ไปที่เมนู File → Import.
3. เลือกแท็บ File แล้วอัปโหลดไฟล์ ShortenURL.postman_collection.json.
4. เมื่อ Import เสร็จ จะเห็น Collection ชื่อ Shorten URL API.

ภายในจะมีตัวอย่าง request เช่น
- POST /api/shorten → ใช้สำหรับสร้าง short URL
- GET /api/r/{shortCode} → ใช้สำหรับ redirect ไปยัง URL จริง
- GET /api/urls→ ใช้ดูข้อมูล url ที่เคยสร้าง