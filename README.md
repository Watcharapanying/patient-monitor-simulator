# Patient Monitor Simulator

ระบบจำลองเครื่อง Monitor ผู้ป่วยสำหรับฝึกสอนและ Simulation ใช้มือถือเป็นรีโมตของผู้สอน เปลี่ยนค่าและคลื่นหัวใจบนจอ Monitor ได้ทันที ไม่ต้องติดตั้งโปรแกรม ไม่ต้องสมัครสมาชิก

## วิธีใช้
1. เปิด `index.html` (หน้าเว็บที่ deploy แล้ว) บนคอมพิวเตอร์หรือทีวี แล้วกด “เปิดจอ Monitor”
2. ใช้มือถือสแกน QR code บนจอ (หรือเปิดหน้าเดียวกันแล้วกรอกรหัสห้อง 6 หลัก)
3. กด “เริ่มแสดงผล” แล้วเริ่ม Simulation

## Deploy
ไฟล์เดียว `index.html` วางบน static host ใดก็ได้
- **GitHub Pages:** Settings → Pages → Branch `main` / root
- **Netlify:** New site → Import from GitHub → เลือก repo นี้ (ไม่ต้องตั้ง build command)

การเชื่อมจอกับมือถือใช้ WebRTC ผ่าน PeerJS public server (ไม่ต้องมี backend) และ BroadcastChannel เมื่อเปิดในเบราว์เซอร์เดียวกัน

## คุณสมบัติ
- คลื่น ECG, Pleth, Capnography พร้อมเสียงบี๊บตามชีพจร (เสียงทุ้มลงเมื่อ SpO₂ ต่ำ) และ Alarm แดง/เหลือง
- จังหวะหัวใจ 28 แบบ, ลักษณะคลื่น ECG 29 แบบ (ST เปลี่ยนตาม lead), 12-Lead แบบเรียลไทม์
- Preset 14 สถานการณ์, ปรับค่าแบบค่อยๆ เปลี่ยน หรือเตรียมค่าแล้วส่งพร้อมกัน, จำลอง CPR และสายหลุด
- ผู้เรียน: Defib (SYNC/Async), Transcutaneous pacing, NIBP/Auto NIBP, เลือก Lead, ปิดเสียง Alarm, Print strip / 12-Lead
- บันทึกเหตุการณ์ส่งไปมือถือผู้สอนพร้อมเวลา สำหรับ Debrief

> ใช้เพื่อการเรียนการสอนเท่านั้น ไม่ใช่อุปกรณ์ทางการแพทย์
