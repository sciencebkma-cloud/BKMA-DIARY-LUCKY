# BKMA Good Luck Station 2027 — The Cheer Up Wall

เว็บไฟล์เดียว (`index.html`) สำหรับบูธ Good Luck Station ของ Baankrumod Pre-Test 2027
มีกำแพงกำลังใจ โหมดฉายขึ้นจอ 16:9 และการ์ดข้อความดาวน์โหลดเป็นรูป โดยดึงการ์ดจาก Google Sheet

## โครงสร้าง

```
index.html            หน้าเว็บทั้งหมด (ฟอนต์และรูปฝังอยู่ในไฟล์)
apps-script/Code.gs   ทางเลือกสำรอง: รับข้อความผ่าน Apps Script (ไม่จำเป็นถ้าใช้ Google Form)
.nojekyll             ให้ GitHub Pages เสิร์ฟไฟล์ตามที่เป็น
```

## เปิดใช้งานบน GitHub Pages

1. สร้าง repository แล้วอัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้
2. Settings → Pages → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save
3. รอประมาณ 1 นาที เว็บจะอยู่ที่ `https://<username>.github.io/<repo>/`

## ตั้งค่าระบบหลังบ้าน (Google Sheet)

แก้ค่าที่บล็อก `const BACKEND` ใน `index.html` (ค้นหาคำว่า `BACKEND`)

| ค่า | ความหมาย |
|---|---|
| `sheetId` | ID ของ Google Sheet (ตั้งไว้แล้ว) ชีตต้องแชร์เป็น "ทุกคนที่มีลิงก์ดูได้" |
| `gid` | เว้นว่าง = แท็บแรก (ปัจจุบันคือแท็บ `Data`) |
| `form.action` | ลิงก์ฟอร์มที่ลงท้าย `/formResponse` |
| `form.name / target / message / lucky` | รหัสช่องกรอกของฟอร์ม เช่น `entry.123456789` |
| `webAppUrl` | URL ของ Apps Script (ใช้เมื่อไม่ใช้ Google Form) |
| `refreshSeconds` | ความถี่ดึงการ์ดใหม่ (วินาที ค่าเริ่มต้น 60) |

### คอลัมน์ในชีต

`Timestamp | StudentName | Target | WishMessage | LuckyItem | Show`

- `Target` เป็นป้ายบนการ์ด ("ถึง …"), `WishMessage` เป็นข้อความ, `StudentName` เป็นชื่อท้ายการ์ด, `LuckyItem` แสดงต่อท้ายชื่อด้วย 🍀
- คอลัมน์ `Show` (ไม่บังคับ): ใส่ `FALSE`, `no`, `0` หรือ `hide` เพื่อซ่อนการ์ดนั้น ช่องว่างหมายถึงแสดง

### ตั้งค่า Google Form

1. สร้างฟอร์มที่มีคำถามตามลำดับ: ชื่อเล่น (สั้น), ส่งถึงใคร (สั้น), ข้อความ (ย่อหน้า, บังคับ), ของนำโชค (สั้น)
2. ไม่เปิด "Collect email addresses" และไม่เปิด "Limit to 1 response"
3. Responses → Link to Sheets → เลือกชีตเดิม
4. ⋮ → **Get pre-filled link** กรอกทุกช่อง แล้วนำรหัส `entry.xxxxxxx` มาใส่ใน `BACKEND.form`
5. `form.action` ใช้ลิงก์ฟอร์มเดียวกัน โดยเปลี่ยนท้ายจาก `/viewform...` เป็น `/formResponse`

## หมายเหตุ

- ข้อความที่เด็กส่งจะปรากฏบนการ์ดของเขาทันที ส่วนเครื่องอื่นและจอฉายเห็นภายในประมาณ 1 นาที
- ทุกข้อความแสดงผลเป็นตัวอักษรล้วน ไม่รันโค้ด HTML
- ชีตเป็นข้อมูลสาธารณะแบบอ่านได้ (ใครมีลิงก์ก็ดูได้) อย่าเก็บข้อมูลส่วนตัวในแท็บนี้
- ถ้าเน็ตหลุด เว็บจะแสดงข้อมูลที่แคชไว้ล่าสุด
- ฟอนต์ Noto Sans / Noto Sans Thai ใช้ตามสัญญาอนุญาต SIL OFL 1.1 (ข้อความสัญญาอยู่ท้ายไฟล์ `index.html`)
