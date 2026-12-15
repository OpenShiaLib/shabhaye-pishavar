# Source QA — shabhaye-pishavar (fa)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 566 |
| blocks | 13259 |
| source → extracted chars | 2,682,694 → 2,698,783 (0.0% lost) |
| print page markers | 1997 |
| footnote refs / bodies | 2240 / 2242 |

## Blocking (0)

- none

## Warnings (17)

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
- 33 paragraph(s) shorter than 12 chars — check for fragments
- 10 chapter(s) with <=2 blocks
- 1 chapter title(s) repeated as the chapter's first paragraph
- back-matter chapter(s), decide keep/mark: فهرست مطالب; فهرست مطالب; در منابع حدیث منع وصیت
- 55 footnote reference(s) with no body (first: ch-023: ['5'])
- 54 orphan footnote body(ies) (first: ch-023: ['2', '3', '4'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
