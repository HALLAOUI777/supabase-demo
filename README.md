# ملاحظاتي — Supabase Demo

تطبيق صفحة واحدة (PWA) كيثبت أن مشروع Supabase كيخدم من الأول للآخر:
تسجيل حساب بالبريد، دخول، كتابة ملاحظات، وقراءة الملاحظات ديالك وحدك (RLS).

## الملفات

| ملف | الدور |
| --- | --- |
| `index.html` | التطبيق كامل: الواجهة، المظهرين (نهار/ليل)، وكل منطق Supabase |
| `manifest.webmanifest` | بيانات PWA (اسم، ألوان، أيقونات، standalone) |
| `sw.js` | service worker بسيط باش التطبيق يتثبت ويخدم بلا إنترنت للواجهة |
| `icon-192.png` / `icon-512.png` / `icon-maskable-512.png` | الأيقونات |

## الإعداد

المشروع والمفتاح العام (publishable) مكتوبين فـ `index.html`:

```js
const SUPABASE_URL = "https://mnrugyltdqgmuvhhzfgl.supabase.co";
const SUPABASE_KEY = "sb_publishable_...";   // مفتاح عمومي، عادي يكون فالصفحة
```

المفتاح العمومي (publishable) مصمم يبان فالكود ديال المتصفح؛ الحماية الحقيقية كتجي من RLS،
وماشي من المفتاح. مفتاح `service_role` عمرو ما يتدار فهاد الملف.

## جدول قاعدة البيانات

شغّل هاد الكود فـ Supabase ← SQL Editor:

```sql
create table if not exists public.notes (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null default auth.uid() references auth.users(id) on delete cascade,
  body text not null,
  created_at timestamptz not null default now()
);

alter table public.notes enable row level security;

create policy "own notes" on public.notes
  for all
  to authenticated
  using (user_id = auth.uid())
  with check (user_id = auth.uid());
```

إلا الجدول ما كانش، التطبيق كيبين رسالة عربية واضحة فبلاصت ما يطيح.

## التشغيل محلياً

```bash
python3 -m http.server 8080
# من بعد حل http://localhost:8080
```

## النشر

GitHub Pages من الفرع `main`، الجذر (`/`).
