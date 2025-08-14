# Restaurant App — نفس الشكل + كل الخصائص + Express/SQLite

هذه الحزمة تستخدم ملفاتك الحالية للواجهة (2025-08-14T12:50:02.235868Z) وتضيف خادم **Express** مع قاعدة بيانات **SQLite**، وصفحات **تتبّع** و**لوحة إدارة**.

## تشغيل محليًا
```bash
npm install
cp .env.example .env   # على ويندوز: copy .env.example .env
npm start
# http://localhost:3000
```

## الربط من الواجهة
- الملف `public/config.js` يحوي:
  - `API_BASE`: اتركها فارغة إذا الواجهة تنخدم من نفس الخادم، أو ضع رابط الخادم عند الفصل.
  - `ADMIN_KEY`: نفس المفتاح في `.env`.
  - العملة/الضريبة/التوصيل.

## الصفحات
- `/` — الواجهة بنفس الشكل الذي زوّدتني به.
- `/track.html` — تتبّع الطلب برقم (6 رموز).
- `/admin.html` — لوحة إدارة الحالات (هيدر `x-admin-key`).

## REST API
- `POST /api/orders` — إنشاء طلب.
- `GET /api/orders/status?order_code=XXXXXX[&phone=]` — حالة.
- `GET /api/admin/orders` — كل الطلبات (مفتاح).
- `PATCH /api/admin/orders/:id/status` — تحديث حالة (مفتاح).

## ملاحظات
- رقم التتبّع 6 رموز.
- الحالات: preparing → on_the_way → delivered + canceled في أي وقت.
- يمكن لاحقًا الترقية إلى PostgreSQL/Prisma بسهولة (أطلب نسخة جاهزة وسأضيفها).
