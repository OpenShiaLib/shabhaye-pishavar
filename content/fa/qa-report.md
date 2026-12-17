# Source QA — shabhaye-pishavar (fa)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 566 |
| blocks | 10891 |
| source → extracted chars | 1,749,605 → 1,757,588 (0.0% lost) |
| print page markers | 1997 |
| footnote refs / bodies | 2265 / 2258 |

## Blocking (0)

- none

## Warnings (15)

- duplicate chapter title x3: مشخصات کتاب
- duplicate chapter title x3: فهرست مطالب
- duplicate chapter title x3: مقدمه استاد حسین انصاریان
- duplicate chapter title x3: مقدمه مدیر مجمع جهانی شیعه شناسی
- duplicate chapter title x2: سؤال دوم:
- duplicate chapter title x3: سؤال سوم:
- duplicate chapter title x2: سؤال چهارم:
- duplicate chapter title x3: درباره مركز
- duplicate chapter title x2: مقدمه
- duplicate chapter title x2: قضاوت منصفانه لازم است
- duplicate chapter title x5: اجازه نامه
- 68 paragraph(s) shorter than 12 chars — check for fragments
- 11 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست مطالب; فهرست مطالب; در منابع حدیث منع وصیت
- 7 footnote reference(s) with no body (first: ch-275: ['١'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
