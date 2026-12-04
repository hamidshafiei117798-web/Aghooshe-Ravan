# آغوش روان — Aghoosh Ravan

پلتفرم تخصصی روانشناسی: معرفی روانشناس، فروش جزوه‌ها و مینی‌دوره‌های آموزشی، ثبت‌نام کارگاه‌های آنلاین، رزرو جلسات تراپی و کوچینگ، حساب کاربری و مدیریت پرونده مراجعان.

> **Chat is temporary. Repository is memory.**
> مخزن و مستندات Markdown آن، منبع حقیقت پایدار پروژه هستند.

## چارچوب حاکم

این پروژه طبق سند **AI Project Development Master Protocol** پیش می‌رود. دو سند حاکم در مسیر `docs/` قرار دارند:

- [AI Project Development Master Protocol](docs/AI-Project-Development-Master-Protocol.md)
- [Universal Project Bootstrap Prompt](docs/Universal-Project-Bootstrap-Prompt.md)

## وضعیت پروژه

وضعیت جاری همیشه در [PROJECT-STATUS.md](PROJECT-STATUS.md) به‌روز نگه داشته می‌شود.
تصمیمات مهم در [DECISIONS.md](DECISIONS.md)، تغییرات در [CHANGELOG.md](CHANGELOG.md)، و قوانین Agent در [AGENTS.md](AGENTS.md).

## ساختار مخزن

```text
/
├── README.md
├── PROJECT-STATUS.md
├── DECISIONS.md
├── CHANGELOG.md
├── AGENTS.md
├── .gitignore
├── docs/                 # مستندات فازها + اسناد حاکم پروتکل
│   ├── AI-Project-Development-Master-Protocol.md
│   ├── Universal-Project-Bootstrap-Prompt.md
│   ├── README.md         # نمای کلی فازها
│   ├── 00-foundation/ … 19-mobile/
└── prompts/              # پرامپت‌های اجرایی فاز ۱۳
```

## پشته فنی

طبق تصمیم D-001 (تأیید مالک، FROZEN)، هسته وب با **PHP / Laravel** پیاده‌سازی می‌شود.
جزئیات نسخه‌های PHP/Laravel، دیتابیس و لایه فرانت‌اند در فاز ۰۹ (معماری) تعیین می‌شود.
