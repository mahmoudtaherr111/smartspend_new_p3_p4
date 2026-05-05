# SmartSpend AI - Phase 3 & 4 Complete Package

## 📦 What's Inside

هذا الملف المضغوط يحتوي على **الجزء الثالث (P3)** و **الجزء الرابع (P4)** كتكملة مباشرة للمشروع الأصلي + P1 + P2.

### Phase 3: Admin Dashboard & RBAC
- ✅ لوحة تحكم كاملة للأدمن
- ✅ نظام أدوار (Admin / Moderator / User)
- ✅ تصدير بيانات (Excel / CSV / JSON)
- ✅ تتبع الجلسات وإلغاؤها
- ✅ نظام تذاكر الدعم
- ✅ طباعة التقارير

### Phase 4: Pro System, Ads & SEO
- ✅ خطط Free / Pro
- ✅ نظام إعلانات للمستخدمين المجانين
- ✅ أكواد الإحالة (Referral Codes)
- ✅ SEO ديناميكي + Sitemap
- ✅ تبديل نماذج AI (Flash / Pro / Ultra / Gemma)

## 📁 Structure

```
smartspend_p3_p4/
├── app/
│   ├── package.json              ← dependencies updated (added xlsx)
│   ├── src/
│   │   ├── App.tsx               ← routes updated (+/pro, +/support)
│   │   ├── print.css             ← print styles
│   │   ├── pages/
│   │   │   ├── Admin.tsx         ← FULL admin dashboard
│   │   │   ├── Support.tsx       ← ticket system
│   │   │   └── Pro.tsx           ← plans & referral
│   │   ├── hooks/
│   │   │   ├── useAdmin.ts
│   │   │   ├── usePro.ts
│   │   │   └── useAds.ts
│   │   └── components/
│   │       ├── ads/
│   │       │   └── AdBanner.tsx
│   │       └── seo/
│   │           └── SEOMeta.tsx
│   ├── api/
│   │   ├── middleware.ts         ← RBAC (public/authed/moderator/admin/pro)
│   │   ├── router.ts             ← all routers combined
│   │   ├── admin-router.ts       ← dashboard, users, roles, sessions
│   │   ├── support-router.ts     ← tickets CRUD
│   │   ├── export-router.ts      ← Excel/CSV/JSON exports
│   │   ├── session-router.ts     ← session tracking
│   │   ├── pro-router.ts         ← plans & subscriptions
│   │   ├── ads-router.ts         ← ad management
│   │   ├── referral-router.ts    ← referral codes
│   │   ├── seo-router.ts         ← SEO & sitemap
│   │   └── ai-router.ts          ← model switching + limits
│   └── db/
│       └── schema.ts             ← ALL tables (users, local_users, expenses,
│                                     categories, reports, sessions, analytics,
│                                     tickets, discount_codes, ai_summaries,
│                                     ads, ad_clicks, referrals, pro_subscriptions,
│                                     seo_pages)
├── README_P3.md
├── README_P4.md
└── README.md                     ← this file
```

## 🚀 Installation Steps

### 1. Extract over existing project
انسخ محتوى المجلد `app/` فوق المشروع الحالي (اللي فيه P1 و P2).

### 2. Install new dependency
```bash
cd app
npm install xlsx
```

### 3. Run database migrations
```bash
npm run db:generate
npm run db:migrate
```

### 4. Update index.css
أضف في `app/src/index.css`:
```css
@import './print.css';
```

### 5. Build & Run
```bash
npm run build
npm run dev
```

## 🔐 RBAC Permissions

| Feature | User | Moderator | Admin |
|---------|------|-----------|-------|
| Record Expenses | ✅ | ✅ | ✅ |
| View Stats | ✅ | ✅ | ✅ |
| AI Analysis | ✅ | ✅ | ✅ |
| View Users List | ❌ | ✅ | ✅ |
| Export Data | ❌ | ✅ | ✅ |
| Manage Tickets | ❌ | ✅ | ✅ |
| Delete Users | ❌ | ❌ | ✅ |
| Change Roles | ❌ | ❌ | ✅ |
| Change Plans | ❌ | ❌ | ✅ |
| Manage Ads | ❌ | ❌ | ✅ |
| Manage SEO | ❌ | ❌ | ✅ |

## 💡 Important Notes

1. **Payment Gateway**: دالة `upgrade` في `pro-router.ts` محاكاة. استبدلها بـ Fawry / Paymob / Stripe.
2. **Ads**: الإعلانات تظهر للمستخدمين `free` فقط. تختفي تلقائياً للـ `pro`.
3. **AI Limits**: المستخدم المجاني محدد بـ 10 طلبات AI يومياً.
4. **SEO**: `<SEOMeta />` يتحدث تلقائياً. استخدمه في كل صفحة جديدة.
5. **Print**: اضغط زر "طباعة" في الأدمن أو `Ctrl+P`.

## 🎯 Next Steps (Optional)
- ربط بوابة دفع حقيقية
- إضافة notifications (email/SMS)
- تحليلات أكثر تفصيلاً
- تطبيق موبايل (React Native)
