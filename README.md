# مختبر الكاش والتسلسل الهرمي للذاكرة | Cache & Memory Hierarchy Lab

**المبرمج مرتضى · Programmer Mortada**

أداة هندسة كمبيوتر حقيقية تعمل بالكامل في المتصفح: أدخل عناوين ذاكرة فعلية (Trace) من برنامجك،
فيحسب المختبر بدقة رياضية سلوك ذاكرتي L1 وL2 بالإعدادات التي تختارها.

A real computer-engineering tool that runs entirely in the browser: enter actual memory
addresses (a trace) from your program and the lab computes exactly how L1/L2 caches with
your chosen configuration behave on them.

## المعاينة الحية | Live preview
https://murtaza-omr.github.io/cache-memory-hierarchy-lab/

## ماذا يحسب؟ | What it computes
- Hits/Misses ونسبها لـ L1 وL2، إخلاءات Evictions، وWritebacks للبلوكات المتسخة
- AMAT وCPI الفعلي ودورات التوقف والتباطؤ بسبب الذاكرة
- تصنيف إخفاقات 3C (إجباري/سعة/تعارض) بذاكرة ظل كاملة الترابط بنفس الحجم
- تقسيم بتات العنوان Tag/Index/Offset، خريطة حرارة المجموعات، منحنى معدل الإخفاق عبر الزمن
- مقارنة إعدادات محفوظة، تصدير JSON/CSV، لوحة تحكم حية، مساعد صابونة AI
- ثنائي اللغة عربي RTL / English LTR

## طريقة الاستخدام | How to use
1. الصق عناوينك (سطر لكل وصول: `R 0x1F40` أو `W 8192`) أو ارفع ملف Trace، أو جرّب المثال الجاهز، أو ولّد نمط وصول تختاره.
2. اضبط حجم L1/L2 وحجم البلوك والترابطية وسياسة الاستبدال (LRU/FIFO) وأزمنة الإصابة وعقوبة RAM.
3. اقرأ لوحة التحكم والرسوم وخريطة الحرارة — تتحدث فوراً مع كل تغيير.
4. احفظ إعداداً للمقارنة، غيّر عاملاً واحداً، وقارن AMAT وCPI في الجدول، ثم صدّر النتيجة.

1. Paste your addresses (one per line: `R 0x1F40` or `W 8192`), upload a trace file, load the sample, or generate a pattern.
2. Set L1/L2 size, block size, associativity, replacement policy (LRU/FIFO), hit times and RAM penalty.
3. Read the dashboard, charts and set heatmap — they update instantly.
4. Save a config, change one knob, compare AMAT/CPI, then export.

## ملاحظة صدق | Honesty note
نموذج دقيق رياضياً للكاش المُعرَّف بإعداداتك على عناوينك (Write-back/Write-allocate، L2 غير شاملة)، وليس قياساً لجهازك الفعلي
(لذلك استخدم عدّادات العتاد مثل perf/VTune). كل الحسابات محلية؛ عناوينك لا تغادر جهازك.

A mathematically exact model of the cache you configured on your addresses (write-back/write-allocate, non-inclusive L2);
it is not a measurement of your real machine (use hardware counters such as perf/VTune).
All computation is local; your addresses never leave your device.

---
المبرمج مرتضى · Programmer Mortada
