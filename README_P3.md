# SmartSpend AI - Phase 3: Admin Dashboard & RBAC

## ✅ What's Included

### 1. Admin Dashboard (app/src/pages/Admin.tsx)
- **Dashboard Stats**: إجمالي المستخدمين، برو، جلسات نشطة، تذاكر مفتوحة، مصاريف
- **User Management**: جدول بكل المستخدمين مع بحث وفلترة
- **Role Management**: تغيير الأدوار (user/moderator/admin) - للأدمن فقط
- **Plan Management**: تغيير الخطط (free/pro) - للأدمن فقط
- **Delete Users**: حذف المستخدم مع كل بياناته - للأدمن فقط
- **Session Tracking**: عرض وإلغاء جلسات كل مستخدم
- **Activity Log**: سجل النشاط الكامل
- **Print**: طباعة لوحة التحكم

### 2. RBAC Middleware (app/api/middleware.ts)
- `publicProcedure` - بدون مصادقة
- `authedProcedure` - يتطلب تسجيل دخول
- `moderatorProcedure` - يتطلب دور moderator أو admin
- `adminProcedure` - يتطلب دور admin
- `proProcedure` - يتطلب خطة pro

### 3. Support Tickets (app/api/support-router.ts + app/src/pages/Support.tsx)
- إنشاء تذاكر دعم من المستخدمين
- ردود المشرفين على التذاكر
- حالات التذاكر: open | in_progress | resolved | closed
- أولويات: low | medium | high | urgent
- تعيين تذاكر للمشرفين

### 4. Data Exports (app/api/export-router.ts)
- تصدير مصاريفي: JSON / CSV / Excel
- تصدير كل المستخدمين (للمشرفين): JSON / CSV / Excel
- فلترة بالتاريخ والنوع

### 5. Session Tracking (app/api/session-router.ts)
- عرض جلساتي
- إلغاء جلسة
- إحصائيات الجلسات للمشرفين
- تتبع الأحداث (trackEvent)

## 📁 Files

```
app/
├── api/
│   ├── middleware.ts        (updated)
│   ├── admin-router.ts      (new)
│   ├── support-router.ts    (new)
│   ├── export-router.ts     (new)
│   ├── session-router.ts    (new)
│   └── router.ts            (updated)
├── src/
│   ├── pages/
│   │   ├── Admin.tsx        (updated - full dashboard)
│   │   └── Support.tsx      (updated - ticket system)
│   └── hooks/
│       └── useAdmin.ts      (new)
└── db/
    └── schema.ts            (updated)
```

## 🔐 Permissions Matrix

| Feature | User | Moderator | Admin |
|---------|------|-----------|-------|
| View Dashboard | ❌ | ✅ | ✅ |
| View Users List | ❌ | ✅ | ✅ |
| Export Data | ❌ | ✅ | ✅ |
| Manage Tickets | ❌ | ✅ | ✅ |
| Change Roles | ❌ | ❌ | ✅ |
| Change Plans | ❌ | ❌ | ✅ |
| Delete Users | ❌ | ❌ | ✅ |
| Revoke Sessions | ❌ | ❌ | ✅ |

## 🚀 Setup

```bash
# 1. Install new dependency
npm install xlsx

# 2. Run migrations
npm run db:generate
npm run db:migrate

# 3. Build & run
npm run build
npm run dev
```
