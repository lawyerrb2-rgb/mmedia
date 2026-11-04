# คลังรูปและวีดิโอ (Supabase + GitHub + Render)

## 1) Supabase
1. สร้างโปรเจกต์ที่ supabase.com
2. เปิด **SQL Editor** แล้วรันไฟล์ `supabase-setup.sql` (สร้าง bucket `media` + policy)
3. ไปที่ **Project Settings → API** คัดลอก `Project URL` และ `anon public key`
4. นำไปใส่ใน `config.js`

## 2) GitHub
```bash
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/<user>/<repo>.git
git push -u origin main
```

## 3) Render
1. New → **Static Site** → เลือก repo
2. Build Command: เว้นว่าง
3. Publish Directory: `.`
4. กด Create Static Site แล้วรอ deploy

## หมายเหตุ
- ตอนนี้ใครก็อัพโหลดได้ (anon) ถ้าจะจำกัดเฉพาะผู้ล็อกอิน ให้เพิ่ม Supabase Auth แล้วแก้ policy `media_insert` เป็น `to authenticated`
- ไฟล์ใหญ่อัพโหลดผ่านระบบ resumable (TUS) ถ้าเน็ตหลุดจะต่อจากเดิมได้

## ขยายเป็น 1 GB ต่อไฟล์
1. **ต้องใช้ Supabase Pro ขึ้นไป** (แพ็กเกจฟรีจำกัดไฟล์ละ 50 MB ตายตัว)
2. Dashboard → **Storage → Settings** → ตั้ง *Global file size limit* เป็น 1 GB (หรือมากกว่า)
3. รัน `supabase-setup.sql` ใหม่ เพื่ออัพเดต limit ของ bucket `media`
4. พื้นที่เก็บไฟล์รวมของ Pro คือ 100 GB แล้วคิดเพิ่มตามการใช้งาน
