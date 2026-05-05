# SmartSpend AI - Phase 4: Pro System, Ads & SEO

## ✅ What's Included

### 1. Pro/Free Plans (app/api/pro-router.ts + app/src/pages/Pro.tsx)
- **Free Plan**: 10 طلبات AI/يوم، إعلانات، بدون تصدير
- **Pro Plan**: AI غير محدود، بدون إعلانات، تصدير، دعم أولوي، تبديل نماذج
- **Upgrade Flow**: محاكاة دفع (استبدل بـ payment gateway حقيقي)
- **Cancel Subscription**: إلغاء الاشتراك وعودة للمجاني

### 2. Ads System (app/api/ads-router.ts + app/src/components/ads/AdBanner.tsx)
- إدارة إعلانات من لوحة الأدمن
- عرض إعلانات للمستخدمين المجانين فقط
- تتبع impressions و clicks
- placements: sidebar | banner | popup
- فترات زمنية للإعلانات

### 3. Referral Codes (app/api/referral-router.ts)
- كل مستخدم ليه كود إحالة فريد
- تطبيق كود إحالة عند التسجيل
- تتبع الإحالات (pending | completed | rewarded)
- مشاركة الكود

### 4. SEO System (app/api/seo-router.ts + app/src/components/seo/SEOMeta.tsx)
- Meta tags ديناميكية لكل صفحة
- Open Graph tags
- Canonical URLs
- Sitemap.xml ديناميكي
- إدارة SEO من الأدمن

### 5. AI Model Switching (app/api/ai-router.ts)
- flash (default) - سريع واقتصادي
- pro - دقيق
- ultra - الأقوى
- gemma - مفتوح المصدر
- حد يومي 10 طلبات للمجاني

## 📁 Files

```
app/
├── api/
│   ├── pro-router.ts        (new)
│   ├── ads-router.ts        (new)
│   ├── referral-router.ts   (new)
│   ├── seo-router.ts        (new)
│   ├── ai-router.ts         (updated - model switching)
│   └── router.ts            (updated)
├── src/
│   ├── pages/
│   │   └── Pro.tsx          (new - plans & referral)
│   ├── components/
│   │   ├── ads/
│   │   │   └── AdBanner.tsx (new)
│   │   └── seo/
│   │       └── SEOMeta.tsx  (new)
│   └── hooks/
│       ├── usePro.ts        (new)
│       └── useAds.ts        (new)
└── db/
    └── schema.ts            (updated)
```

## 🎯 Features for Free vs Pro

| Feature | Free | Pro |
|---------|------|-----|
| AI Requests | 10/يوم | غير محدود |
| Ads | ✅ | ❌ |
| Export Data | ❌ | ✅ |
| Advanced Stats | ❌ | ✅ |
| Priority Support | ❌ | ✅ |
| AI Model Switch | ❌ | ✅ |

## 🚀 Setup

```bash
# 1. Install dependencies
npm install xlsx

# 2. Run migrations
npm run db:generate
npm run db:migrate

# 3. Add to App.tsx routes:
# <Route path="/pro" element={<Pro />} />
# <Route path="/support" element={<Support />} />

# 4. Use SEOMeta in pages:
# <SEOMeta path="/page" title="Title" />

# 5. Use AdBanner in layout:
# <AdBanner />

# 6. Build & run
npm run build
npm run dev
```

## 💡 Notes
- استبدل `upgrade` في pro-router.ts ببوابة دفع حقيقية (Fawry, Vodafone Cash, Paymob)
- الـ Ads تظهر للمستخدمين free فقط (تتحقق من `user.plan`)
- SEO meta tags تتحدث تلقائياً عند تغيير الصفحة
