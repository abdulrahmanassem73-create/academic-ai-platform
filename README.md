# Academic AI Study System

منصة تعليمية ذكية (واجهة React) تساعد الطالب على:
- رفع ملفات المحاضرات (PDF/صور)
- استخراج النص داخل المتصفح
- توليد شرح Markdown وأسئلة (محاكاة أو عبر Gemini API)
- اختبار تفاعلي + لوحة نتائج ورسوم بيانية
- مكتبة دائمة للمستخدم (محاكاة localStorage)

## التقنيات المستخدمة
- React 19 + TypeScript + Vite
- Tailwind CSS v4 + shadcn/ui
- RTL + Dark Mode
- framer-motion (Animations)
- recharts (Charts)
- react-markdown + remark-gfm + KaTeX (LaTeX)
- pdfjs-dist (PDF text extraction)
- tesseract.js (OCR للصور)

## التشغيل محلياً
```bash
pnpm install
pnpm dev
```

## بناء نسخة Production
```bash
pnpm build
pnpm preview
```

## ملاحظات مهمة
- **Gemini API Key** يتم حفظه في `localStorage/sessionStorage` للتجارب فقط. في الإنتاج يجب نقل الاستدعاء إلى Backend.
- استخراج النص من ملفات Word (DOC/DOCX) غير مفعّل حالياً.

## النشر (Deployment)
المشروع جاهز للنشر على منصات Static مثل:
- Vercel
- Netlify

قم برفع مشروع Vite (مجلد `dist`) أو اربط المستودع ثم فعّل Build Command: `pnpm build` و Output: `dist`.
