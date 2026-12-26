# Christmas Tree 🎄

واجهة عربية لإنشاء شجرة رأس السنة ومشاركة رابطها لجمع رسالة وهدية مجهولتين من كل زائر.

## البنية الحالية
- Frontend: `index.html` (static, responsive, Arabic RTL).
- Backend: Supabase Edge Function `christmas-tree-api`.
- Database: مشروع Supabase الحالي `connectx` معزول بجداول `ct_trees` و`ct_contributions`؛ لم يتم تعديل جداول ConnectX الحالية.
- Auth: Supabase Auth بالبريد الإلكتروني وكلمة المرور لأصحاب الأشجار.
- Security: RLS مفعّل على الجدولين، ولا توجد صلاحيات مباشرة لـ anon/authenticated. عمليات البيانات تمر عبر Edge Function بخادم Supabase.

## موعد الكشف
يفتح المحتوى في `2027-01-01 00:00:00 Asia/Baghdad`، الموافق `2026-12-31T21:00:00Z`.

## النشر الحالي\n- الموقع: https://christmas-tree-sedo2000s-projects.vercel.app\n- Supabase Function: https://kxkdkgcrgzhoicuulgzr.supabase.co/functions/v1/christmas-tree-api\n\n## تشغيل محلي
افتح `index.html` عبر خادم static محلي. لا تضع أي secret/service-role key في ملفات الواجهة أو المستودع.

## ملاحظات قبل الإطلاق
1. في Supabase Dashboard > Authentication > URL Configuration، اضبط Site URL على https://christmas-tree-sedo2000s-projects.vercel.app وأضف النطاق نفسه إلى Redirect URLs. فعّل Email provider.
2. اختبر إنشاء الحساب وتأكيد البريد وتسجيل الدخول.
3. اختبر المشاركة من متصفحين مختلفين ومنع الإرسال المكرر لنفس رمز الزائر.
4. راجع إعدادات البريد/SMTP حتى تصل رسائل التحقق بصورة موثوقة.
5. اختبر Edge Function على النطاق النهائي ثم افحص RLS وSecurity Advisors.
