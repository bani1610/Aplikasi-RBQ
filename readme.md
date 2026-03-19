# 📱 EduQur'an - Aplikasi Komunikasi Sekolah & Pantau Hafalan

> Solusi digital terintegrasi untuk komunikasi antara Guru, Wali Murid, dan Admin Sekolah, dengan fokus pada transparansi perkembangan anak secara real-time.

---

## 🎯 MVP (Minimum Viable Product)

### 👨‍👩‍👧 Wali Murid (Mobile)
- Dashboard kondisi anak
- Progress hafalan (Tahfizh, Tahsin, Prasekolah)
- Chat dengan guru
- Broadcast pengumuman
- Tagihan SPP + upload bukti
- Kritik & saran (tidak anonim, identitas tercatat untuk tindak lanjut)

### 👳‍♂️ Guru (Mobile)
- Dashboard kelas
- Input progress hafalan
- Absensi harian
- Chat wali murid

### 💻 Admin (Web)
- Manajemen guru & murid
- Pembagian kelas
- Verifikasi pembayaran
- Broadcast pengumuman
- Dashboard kritik & saran (monitoring & tindak lanjut)

---

## 🧱 System Architecture

- Mobile App (Flutter) → Supabase
- Web Admin (Next.js) → Supabase
- Supabase:
  - Auth (login & role)
  - PostgreSQL (database)
  - Storage (bukti transfer)
  - Realtime (chat & notifikasi)

Flow:
User → App → Supabase → Realtime → User lain

---

## 🛠️ Tech Stack

- Mobile: Flutter (Riverpod/BLoC)
- Web: Next.js + Tailwind CSS
- Backend: Supabase (PostgreSQL)
- Notification: Firebase Cloud Messaging (FCM)
- Design: Figma

---

## 🗃️ Database Schema (Draft)

### users
- id
- name
- role (admin | guru | wali)
- phone

### students
- id
- name
- class_id
- parent_id

### classes
- id
- name
- teacher_id

### progress
- id
- student_id
- surah
- ayat
- note
- date

### attendance
- id
- student_id
- status (hadir/izin/sakit)
- date

### payments
- id
- student_id
- amount
- status (pending, verified)
- proof_url

### messages
- id
- sender_id
- receiver_id
- message
- created_at

### announcements
- id
- title
- content
- created_at

### feedbacks
- id
- user_id (wali murid)
- message
- category (guru | sekolah | sistem)
- status (pending | reviewed | resolved)
- admin_note
- created_at

---

## 🔐 Role Permissions

### Admin
- Full access semua data
- Melihat & mengelola feedback

### Guru
- Akses murid di kelasnya
- Input progress & absensi

### Wali Murid
- Akses data anaknya
- Mengirim feedback (tidak anonim)

---

## 📂 Project Structure

### Mobile (Flutter)
lib/
- features/
- widgets/
- services/
- models/

### Web Admin (Next.js)
src/
- pages/
- components/
- services/

---

## 🚀 Setup Project

### 1. Clone Repository
git clone <repo-url>

### 2. Install Dependencies
flutter pub get  
npm install  

### 3. Setup ENV
SUPABASE_URL=  
SUPABASE_ANON_KEY=  

### 4. Run
flutter run  
npm run dev  

---

## 🤖 AI Development Guide

Gunakan format ini:

Context:
- Project: EduQur'an
- Stack: Flutter, Next.js, Supabase
- Role: admin, guru, wali murid

Rules:
- Gunakan Supabase sebagai backend utama
- Hindari backend custom
- Ikuti struktur database

Contoh:
"Buatkan query Supabase untuk mengambil feedback berdasarkan category 'guru'"

---

## 🗺️ Roadmap

1. Planning & Design
2. Backend (Supabase)
3. Web Admin
4. Mobile App
5. Testing
6. Launch

---

## 📌 Notes

- Fokus ke MVP
- Jangan over-engineering
- Validasi ke user secepat mungkin