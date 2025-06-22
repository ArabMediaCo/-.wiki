استخدم هذا التنسيق لاستيراد الوسائط بكميات كبيرة إلى موقع مشاهداتي. كل صف يمثل نسخة واحدة من الوسائط. ثم حفظها بتنسيق CSV
يمكنك انشاء الملف عبر برنامج الاكسل

عنوان العمود | مطلوب؟ | قيمة مثال | ملاحظات
-- | -- | -- | --
media_id | نعم | 12345 | معرّف العنصر لدى المزود المحدد. يجب أن يكون فريدًا لكل من (source, media_type).
source | نعم | tmdb | أحد القيم: tmdb، mal، mangaupdates، igdb، openlibrary، hardcover، comicvine، manual.
media_type | نعم | movie | أحد القيم: tv، season، episode، movie، anime، manga، game، book، comic.
title | لا | Inception | اتركه فارغًا لتمكين YamTrack من جلب العنوان تلقائيًا من المزود.
image | لا | https://image.tmdb.org/t/p/w500/… | رابط الملصق/الغلاف العام. اتركه فارغًا ليسحب YamTrack الصورة تلقائيًا.
season_number | شرطي | 2 | مطلوب عندما يكون media_type = season؛ ومطلوب أيضًا (مع episode_number) عندما يكون media_type = episode.
episode_number | شرطي | 5 | مطلوب عندما يكون media_type = episode؛ متجاهل في باقي الحالات.
score | لا | 8.5 | قيمة عشرية من 0 إلى 10 (يُخزن داخليًا كعدد صحيح من 100 نقطة).
status | نعم | Completed | أحد القيم: Completed، In progress، Planning، Paused، Dropped. مطابقة تامة لحالة الأحرف.
notes | لا | Watched in cinema | نص حر (يدعم Markdown).
start_date | لا | 2023-01-16 03:56:13+00:00 | طابع زمني كامل بتنسيق ISO-8601 مع المنطقة الزمنية YYYY-MM-DD HH:MM:SS±HH:MM.
end_date | لا | 2023-02-10 22:15:00+00:00 | نفس تنسيق start_date.
progress | لا | 10 | تقدّم رقمي (مثل عدد الحلقات أو الفصول). متجاهل للوسائط التي لا يُتتبع التقدم فيها.
