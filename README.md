# Lamplaimat Police Data Center

เว็บแอพ (PWA) ศูนย์ข้อมูลตำรวจ อ.ลำปลายมาศ — โฮสต์บน GitHub Pages ติดตั้งลงมือถือได้

## วิธีเผยแพร่
1. สร้าง repository ใหม่บน GitHub (เช่น `lamplaimat-app`)
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ (รวม `.nojekyll`) ไปที่ branch `main`
3. Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save
4. รอ 1–2 นาที จะได้ลิงก์ `https://<ชื่อผู้ใช้>.github.io/lamplaimat-app/`

## ติดตั้งเป็นแอพ
- Android (Chrome): เมนู ⋮ → *ติดตั้งแอป* / *เพิ่มไปยังหน้าจอหลัก*
- iPhone (Safari): ปุ่มแชร์ → *เพิ่มลงในหน้าจอโฮม*

## หมายเหตุ
- ลิงก์ `API_URL` (Google Apps Script) ใน `index.html` จะมองเห็นได้สาธารณะเหมือนเดิม อย่าใส่รหัสผ่านหรือคีย์ลับในไฟล์
- ถ้าแก้ `index.html` แล้วผู้ใช้ไม่เห็นการเปลี่ยนแปลง ให้เปลี่ยนเลข `CACHE` ใน `sw.js` (เช่น `lpm-v2`)
