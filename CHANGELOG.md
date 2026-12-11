# CHANGELOG

تغییرات مهم پروژه به ترتیب زمانی (جدیدترین در بالا).

## [Phase 02] — 2026-12-11 — Market Research
- تحقیق واقعی وب با WebSearch؛ تولید شش فایل در `docs/02-research/`: `01-market-overview.md`, `02-competitors.md`, `03-competitive-matrix.md`, `04-user-pain-research.md`, `05-market-gaps.md`, `06-research-sources.md`.
- ۳۴ منبع واقعی (S1..S34): منابع علمی همتادار (PMC/PubMed/Nature/Frontiers/Archives of Iranian Medicine)، گزارش‌های بازار، وب‌سایت‌های رقبا، نهادهای رسمی (PCOIRAN/irimc).
- آمار واقعی ایران: رتبهٔ دوم جهان شیوع اختلالات روانی؛ ~۳۱٪ جمعیت مبتلا؛ IranMHS شیوع ۲۳٫۶٪؛ بار بیماری ۱۰٫۳۱٪.
- رقبای مستقیم: سیمیاروم، هانه، medinfinit، Hamrah Care (چنددرمانگر، تراپی‌محور، تمرکز دیاسپورا).
- یافتهٔ کلیدی: ابهام نظارتی (PCOIRAN پروانهٔ اشتغال الزامی؛ irimc: پلتفرم‌های مشاوره آنلاین مجوز ندارند) → بررسی حقوقی A-013/A-014 الزامی.
- ۹ فرصت بازار (GAP-1..GAP-9) با اولویت‌بندی MVP.
- Research Gate: PASS (Problem/Competitors/UserPain/Assumptions ✓).
- وضعیت: pushed به GitHub (شاخه main).

## [Phase 01] — 2026-12-11 — Idea Development
- تولید چهار فایل فاز ۰۱ در `docs/01-idea/`: `01-problem-definition.md`, `02-solution-hypotheses.md`, `03-assumptions.md`, `04-critical-questions.md`.
- تعریف مسئله (Problem Statement، Root Problem، Symptoms، Existing Workarounds، شدت/فراوانی/هزینه).
- بررسی پنج راه‌حل (H1..H5) با تحلیل مزایا/معایب/پیچیدگی/هزینه/ریسک/قابلیت توسعه/درآمدزایی؛ RECOMMENDATION: H1 (پلتفرم یکپارچه) با MVP تقلیل‌یافته در فاز ۰۴.
- استخراج ۱۵ فرض (A-001..A-015) با وضعیت‌های UNTESTED/SUPPORTED؛ فرضیات قانونی (A-013/A-014) برای بررسی حقوقی پیش از Launch Gate.
- ثبت ۸ سؤال بحرانی (Q-001..Q-008)؛ پاسخ منفی به Q-001/Q-002/Q-003 می‌تواند PIVOT/NO-GO در فاز ۰۳.
- داده‌های آماری بازار در این فاز UNKNOWN؛ در فاز ۰۲ تحقیق می‌شوند.
- وضعیت: pushed به GitHub (شاخه main).

## [Phase 00] — 2026-12-11 — Project Foundation
- تولید سه فایل فاز ۰۰ در `docs/00-foundation/`: `00-project-brief.md`, `01-vision.md`, `02-success-definition.md`.
- ثبت ساختاریافته ورودی پروژه (آغوش روان): نام، مسئله، راه‌حل، کاربران، بازار، مدل محصول/کسب‌وکار، محدودیت‌های FROZEN.
- ثبت ۵ فرض اولیه (A-001..A-005)؛ A-002 (نام/نقش «یاسمن») در انتظار تأیید مالک.
- تعریف Vision / Mission / Long-term Goal / Product Philosophy / Core Value Proposition / Non-vision.
- تعریف معیارهای موفقیت (پروژه / MVP / ۶‌ماهه / ۱‌ساله) و شرایط شکست ایده.
- پیاده‌سازی همچنان LOCKED (طبق Bootstrap Prompt §55).
- وضعیت: pushed به GitHub (شاخه main).

## [Stage 0.1] — 2026-12-05 — تصمیم پشته فنی و پوش به GitHub
- D-001 قطعی شد: هسته وب با **PHP/Laravel** (گزینه A) — با تأیید صریح مالک. شرح Next.js/Supabase لغو شد.
- D-002: تأیید کامیت/پوش مرحله ۰ به مخزن GitHub `hamidshafiei117798-web/Aghooshe-Ravan` (شاخه main).
- کل ساختار مرحله ۰ (۳۰ فایل) به GitHub پوش شد.
- مسیر فاز ۰۹ (معماری) باز شد؛ Blocker برطرف شد.

## [Stage 0] — 2026-12-05 — Repository Foundation
- ایجاد ساختار کامل مخزن مطابق AI Project Development Master Protocol.
- قرار دادن دو سند حاکم در `docs/`:
  - `docs/AI-Project-Development-Master-Protocol.md`
  - `docs/Universal-Project-Bootstrap-Prompt.md`
- ایجاد فایل‌های ریشه: `README.md`, `PROJECT-STATUS.md`, `DECISIONS.md`, `CHANGELOG.md`, `AGENTS.md`, `.gitignore`.
- ایجاد پوشه‌های فاز `docs/00-foundation/` تا `docs/19-mobile/` با README هر فاز.
- ایجاد پوشه `prompts/` برای فاز ۱۳.
- ثبت تصمیم D-000 (چارچوب حاکم FROZEN) و D-001 (تعارض پشته فنی OPEN).
- وضعیت: در انتظار تأیید مالک جهت کامیت/پوش به GitHub.
