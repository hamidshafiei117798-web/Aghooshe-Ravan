# 01 — Validation Plan — آغوش روان (Aghoosh Ravan)

- **Document Status:** DRAFT (Phase 03)
- **Date:** 2026-12-11
- **منبع فرضیات:** `docs/01-idea/03-assumptions.md` (A-001..A-015) و `docs/01-idea/04-critical-questions.md` (Q-001..Q-008).

---

## هدف
اعتبارسنجی فرضیات حیاتی پیش از تعریف محصول (فاز ۰۴) و تصمیم Go/No-Go.

## فرضیات حیاتی برای اعتبارسنجی (اولویت‌بندی‌شده)

### حیاتی — Must validate
| ID | فرضیه | روش اعتبارسنجی | وضعیت |
|---|---|---|---|
| A-001 | تقاضای واقعی برای رزرو آنلاین جلسات روانشناسی فارسی | Competitor Demand + Community Demand + (توصیه: Waitlist/Interview) | IN PROGRESS (فاز ۰۳) |
| A-008 | اعتماد مراجعان به پلتفرم آنلاین برای دادهٔ روانشناختی | User Pain Research + (توصیه: Interview/Survey) | IN PROGRESS (فاز ۰۲ درد تأیید شد) |
| A-013 | مجاز بودن قانونی تراپی/کوچینگ آنلاین در ایران | بررسی حقوقی صریح (حقوقدان) | ACTION REQUIRED (مالک) |
| A-014 | مجاز بودن ذخیرهٔ پروندهٔ روانشناختی با رعایت حریم خصوصی | بررسی حقوقی صریح | ACTION REQUIRED (مالک) |

### مهم — Should validate
| ID | فرضیه | روش | وضعیت |
|---|---|---|---|
| A-002 | یاسمن ارائه‌دهندهٔ اصلی (تک‌روانشناس) | تأیید مالک | ACTION REQUIRED (مالک) |
| A-003 | درگاه پرداخت/پیامک ایرانی پایدار | بررسی فنی | TODO (فاز ۰۹/۱۱) |
| A-006 | تقاضا برای خرید محتوای آموزشی روانشناسی | Competitor Demand (روان‌آموز/جزوه‌بان فعال) + Interview | IN PROGRESS |
| A-010 | مدل تراکنشی مناسب | Competitor Demand (رقبا تراکنشی) | SUPPORTED |
| A-015 | واحد اقتصادی مثبت | تحلیل قیمت‌گذاری + Interview | TODO (فاز ۰۴) |

### کم‌اولویت — May defer
| ID | فرضیه | وضعیت |
|---|---|---|
| A-004, A-005, A-007, A-009, A-011, A-012 | (رفتاری/فنی) | SUPPORTED یا TODO (فاز ۰۹) |

## روش‌های اعتبارسنجی (نگاشت به فایل `02-demand-validation.md`)
1. Search Demand — قابل انجام وب ✓
2. Competitor Demand — قابل انجام وب ✓
3. Community Demand — قابل انجام وب ✓
4. Landing Page Test — ACTION REQUIRED (مالک)
5. Waitlist — ACTION REQUIRED (مالک)
6. Interviews — ACTION REQUIRED (مالک)
7. Survey — ACTION REQUIRED (مالک)
8. Prototype Test — Post-MVP

## معیار عبور (Definition of Validated)
- یک فرضیه VALIDATED وقتی شواهد کافی از ≥۲ روش مستقل آن را تأیید کنند.
- یک فرضیه REJECTED وقتی شواهد مستند آن را رد کنند.
- در نبود شواهد کافی، ASSUMPTION باقی می‌ماند و در Go/No-Go به‌عنوان ریسک ثبت می‌شود.
