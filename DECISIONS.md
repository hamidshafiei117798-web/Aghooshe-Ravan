# DECISIONS

هر تصمیم مهم پروژه در این فایل ثبت می‌شود.

## D-000 — چارچوب حاکم پروژه
- **Date:** 2026-12-05
- **Context:** مالک دو سند «AI Project Development Master Protocol» و «Universal Project Bootstrap Prompt» را به‌عنوان چارچوب حاکم پروژه تعیین کرد.
- **Decision:** این دو سند منبع حقیقت و چارچوب اجباری توسعه پروژه هستند. وضعیت: **FROZEN**.
- **Reason:** دستور صریح مالک مبنی بر تطبیق مسیر پروژه با این فایل‌های دستوری.
- **Consequences:** ترتیب فازها، دروازه‌های کیفیت، و قوانین Agent این اسناد برای کل پروژه الزامی است.
- **Reversible?:** خیر — مگر با دستور صریح جدید مالک و ثبت Decision جدید.

## D-001 — انتخاب پشته فنی هسته وب (DECIDED → FROZEN)
- **Date (decided):** 2026-12-05
- **Context:**
  - پروتکل حاکم (D-000) قید می‌کند: زبان سمت سرور MUST زبان PHP باشد؛ فریمورک اصلی MUST Laravel باشد؛ انتخاب پشته دیگر برای هسته وب بدون دستور صریح جدید مالک مجاز نیست.
  - شرح اولیه پروژه پیشنهاد داده بود: Frontend = Next.js/React/TypeScript/Tailwind؛ Backend = Supabase یا بک‌اند مستقل؛ DB = PostgreSQL.
- **Options:**
  - (A) پیروی از پروتکل حاکم → هسته وب با **PHP/Laravel**.
  - (B) لغو صریح قید PHP/Laravel → هسته وب با **Next.js + Supabase/PostgreSQL**.
- **Decision:** **گزینه (A) — هسته وب با PHP/Laravel.** مالک صریحاً پروژه را در قالب PHP/Laravel تأیید کرد.
- **Reason:** دستور صریح مالک، منطبق با چارچوب حاکم (D-000).
- **Consequences:**
  - معماری، دیتابیس، احراز هویت OTP، درگاه پرداخت ایرانی و پیامک ایرانی همگی روی Laravel/PHP طراحی می‌شوند.
  - پیشنهاد Next.js/Supabase در شرح اولیه لغو می‌شود. در صورت نیاز به رابط پویا، لایه فرانت‌اند درون Laravel (Blade / Inertia / Livewire) در فاز ۰۹ تصمیم‌گیری می‌شود.
  - PostgreSQL می‌تواند به‌عنوان دیتابیس Laravel استفاده شود.
- **Reversible?:** خیر — مگر با دستور صریح جدید مالک و ثبت Decision جدید.
- **Status:** FROZEN. مسیر فاز ۰۹ (معماری) باز شد؛ Blocker برطرف شد.

## D-002 — کامیت مرحله ۰ به مخزن GitHub
- **Date:** 2026-12-05
- **Context:** مرحله ۰ (Repository Foundation) تکمیل شد؛ مالک تأیید کرد این مرحله به مخزن GitHub کامیت و پوش شود.
- **Decision:** کل ساختار مرحله ۰ (فایل‌های ریشه + پوشه فازها + دو سند حاکم + prompts) به شاخه `main` مخزن `hamidshafiei117798-web/Aghooshe-Ravan` پوش شود.
- **Reason:** دستور صریح مالک.
- **Reversible?:** بله (تاریخچه git قابل بازگشت است)؛ محتوای مستندات پایدار باقی می‌ماند.

> طبق قوانین AI Behavior، AI حق ندارد Recommendation خود را بدون اجازه مالک به Decision تبدیل کند. D-001 با دستور صریح مالک به Decision تبدیل شد.
