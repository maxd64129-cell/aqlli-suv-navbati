
# Aqlli Suv Navbati

Qishloq xo'jaligida suv taqsimotini boshqarish ilovasi (Web, o'zbek tilida).

## Tarkib
- `supabase/001_init.sql` — baza: profiles, villages, mahallas, hududs, canals, ers, queue, sessions, notifications, audit_logs + navbat dvigateli (recalc_queue) va RPC funksiyalar.
- `supabase/002_rls.sql` — xavfsizlik: RLS siyosatlari (har kim faqat o'z ma'lumotini ko'radi, suvchi faqat o'z hududini boshqaradi).
- `supabase/seed.sql` — demo qishloq va mahalla.
- `src/` — Next.js ilova: kirish (SMS OTP), suv oluvchi kabineti, suvchi paneli, admin paneli.

## Navbat hisoblash qoidalari
1. Har bir yerning `duration_minutes` (suv davomiyligi) suvchi yoki admin tomonidan belgilanadi — tizim hech narsani o'ylab topmaydi.
2. Bir ariqda navbatlar ketma-ket: har navbat oldingisining tugashidan keyin boshlanadi.
3. Suvni boshlashda haqiqiy vaqt sessiyaga yoziladi; keyingi navbatlar o'sha vaqtdan qayta hisoblanadi.
4. Bir vaqtning o'zida bir ariqda faqat bitta suv beriladi (`IN_PROGRESS` tekshiruvi).
5. Har qo'lda o'zgartirish `audit_logs` ga yoziladi.

## Ishga tushirish
1. Supabase loyiha yarating → SQL Editor'da `001_init.sql`, keyin `002_rls.sql`, keyin `seed.sql` ishga tushiring.
2. Authentication → Providers → Phone yoqing (SMS uchun Twilio/Vonage kaliti kerak).
3. Terminalda:
   ```
   npm install
   cp .env.example .env.local   # Supabase URL va anon key yozing
   npm run dev
   ```
4. Birinchi kiring, keyin SQL Editor'da:
   ```sql
   update profiles set role = 'ADMIN' where phone = '+99890XXXXXXX';
   ```
5. Admin panelidan qishloq, mahalla, hudud, ariq qo'shasiz, suvchiga rol va mahalla berasiz, suv oluvchi va yerlarni ro'yxatga olasiz.

## Keyingi imkoniyatlar
- Telegram bot integratsiyasi (aynan shu bazaga ulanadi).
- SMS xabarnomalar.
- PDF/Excel hisobot eksporti.
