# Bunda Chila – Rental Management System (Tahap 1)

## 1. Supabase
1. Buat akun di supabase.com → **New project** (region Singapore), simpan password database.
2. Buka **SQL Editor** → **New query** → tempel isi `supabase/migrations/001_schema.sql` → **Run**.
3. **Authentication → Providers → Email**: aktifkan. Matikan **Allow new users to sign up** setelah akun Owner dibuat.
4. **Authentication → Users → Add user**: buat akun Anda dulu (centang *Auto Confirm*). **User pertama otomatis menjadi Owner.**
5. **Project Settings → API**: salin *Project URL* dan *anon public key*.

## 2. Jalankan lokal
```
npm install
cp .env.example .env.local   # isi URL dan anon key
npm run dev
```
Buka http://localhost:3000 lalu masuk.

## 3. Deploy ke Vercel
1. Unggah folder ini ke repositori GitHub.
2. vercel.com → **Add New Project** → pilih repositori.
3. **Environment Variables**: isi `NEXT_PUBLIC_SUPABASE_URL` dan `NEXT_PUBLIC_SUPABASE_ANON_KEY`.
4. **Deploy**.

## 4. Pasang di iPhone
Buka alamat Vercel di Safari → tombol Bagikan → **Tambah ke Layar Utama**.
