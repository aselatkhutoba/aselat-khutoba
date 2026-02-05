# 🚀 دليل نشر التطبيق على Vercel

## الخطوات المطلوبة:

### 1️⃣ رفع المشروع على GitHub
```bash
# إنشاء مستودع جديد على GitHub
# ثم قم بتنفيذ الأوامر التالية:
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/aselat-khutoba.git
git push -u origin main
```

### 2️⃣ ربط المشروع بـ Vercel

1. اذهب إلى [vercel.com](https://vercel.com)
2. سجل دخول بحساب GitHub
3. اضغط على "Add New Project"
4. اختر مستودع `aselat-khutoba`
5. أضف متغيرات البيئة (Environment Variables):
   - `VITE_CONVEX_URL` = قيمة من ملف `.env.local`
6. اضغط "Deploy"

### 3️⃣ ربط الدومين من Namecheap

بعد نشر المشروع على Vercel:

1. **في Vercel:**
   - اذهب لإعدادات المشروع → Domains
   - أضف `aselat-khutoba.com`
   - ستحصل على nameservers مثل:
     ```
     ns1.vercel-dns.com
     ns2.vercel-dns.com
     ```

2. **في Namecheap:**
   - اذهب لـ Domain List
   - اضغط "Manage" بجانب `aselat-khutoba.com`
   - اختر **Custom DNS**
   - أدخل nameservers من Vercel:
     ```
     ns1.vercel-dns.com
     ns2.vercel-dns.com
     ```
   - احفظ التغييرات

3. **انتظر الانتشار:**
   - يستغرق من 1-24 ساعة (عادة أقل من ساعة)
   - تحقق من [whatsmydns.net](https://whatsmydns.net)

### 4️⃣ التحقق من النشر

بعد اكتمال الانتشار:
- زر `https://aselat-khutoba.com`
- يجب أن يعمل التطبيق بشكل كامل! ✅

---

## 📝 ملاحظات مهمة:

- ✅ ملف `vercel.json` جاهز للنشر
- ✅ إعدادات الأمان مفعلة
- ✅ إعادة التوجيه للصفحة الرئيسية جاهزة
- ⚠️ لا تنسَ إضافة `VITE_CONVEX_URL` في متغيرات البيئة

## 🎥 فيديوهات مساعدة:

- [كيفية رفع مشروع على Vercel](https://www.youtube.com/results?search_query=deploy+vite+app+to+vercel)
- [ربط دومين Namecheap بـ Vercel](https://www.youtube.com/results?search_query=connect+namecheap+domain+to+vercel)

---

**محتاج مساعدة؟** أنا هنا لمساعدتك في أي خطوة! ✨
