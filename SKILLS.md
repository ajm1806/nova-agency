# Skills Reference

جميع السكيلز المتاحة في هذا الـ workspace مرتبة حسب الفئة.

---

## 1. التخطيط والمشاريع

### Project Planner
**المسار:** `.agents/skills/project-planner/SKILL.md`
**التشغيل:** "plan project" / "create project plan" / "project planning" / "build project timeline"

إنشاء خطط مشاريع شاملة مع جداول زمنية وتبعيات وتوزيع موارد. يتبع منهجية ID8Pipeline بـ 11 مرحلة.

**سير العمل:**
1. **خطة جديدة** — Discovery → Scope → WBS → Timeline → Resources → Documentation
2. **تحديث خطة موجودة** — مقارنة التقدم الفعلي بالمخطط وإعادة الحساب
3. **Kickoff سريع** — One-liner + 3-5 features + 2-week sprint

**المخرجات:** `PROJECT_PLAN.md` + `PIPELINE_STATUS.md`

**قياس الحجم:**
| الحجم | المدة | الفريق |
|-------|-------|--------|
| Micro (POC) | 1-2 أسابيع | 1-2 أشخاص |
| Small (MVP) | 1-2 أشهر | 2-4 أشخاص |
| Medium | 3-6 أشهر | 4-8 أشخاص |
| Large | 6-12 شهر | 8+ أشخاص |

---

### Prompt Blueprint
**المسار:** `.claude/commands/prompt-blueprint.md`
**التشغيل:** "prompt contract" / "define success criteria" / "spec this out" / "أبي contract" / "حدد معايير النجاح"

كتابة عقد منظم من 4 أجزاء قبل كتابة أي كود لتحديد معنى "الإنجاز" بدقة.

**هيكل العقد:**
```
GOAL:        ما هو النجاح؟ (مع رقم قابل للقياس)
CONSTRAINTS: الحدود الثابتة غير القابلة للتفاوض
FORMAT:      شكل المخرج بالضبط
FAILURE:     الشروط التي تعني "لم ينتهِ بعد"
```

**الخطوات:** استقبال المهمة → توليد العقد → التحقق → التنفيذ → التحقق الذاتي → التسليم

**متى تستخدمه:** Infrastructure / APIs / البناء المعقد / المهام عالية الجودة
**متى لا تستخدمه:** النماذج الأولية السريعة / الإصلاحات البسيطة

---

### Prompt Discovery
**المسار:** `.claude/commands/prompt-discovery.md`
**التشغيل:** "ask me questions first" / "clarify before starting" / "اسألني قبل لا تبدأ" / "أبي أسئلة أول"

إجبار الـ agent على طرح 5 أسئلة توضيحية قبل البدء بالتنفيذ لتجنب الافتراضات الصامتة.

**الخطوات:**
1. استقبال المهمة — لا تبدأ التنفيذ
2. فحص المشروع (CLAUDE.md / الكود الموجود)
3. توليد 5 أسئلة مرتبة بالأثر
4. إرسال الأسئلة دفعة واحدة (بالعربي)
5. دمج الإجابات في الخطة
6. التنفيذ

**فئات الأسئلة:** Scope / Technical choices / Edge cases / Performance / Integration / UX

---

## 2. التطوير

### Fullstack Developer
**المسار:** `.claude/skills/fullstack-developer/SKILL.md`
**التشغيل:** بناء تطبيقات ويب / React / Next.js / Node.js / APIs / قواعد بيانات / deployment

خبرة تطوير ويب متكاملة تغطي Frontend + Backend + Database + DevOps.

**Stack المدعوم:**

| الطبقة | التقنيات |
|--------|----------|
| Frontend | React, Next.js, TypeScript, Tailwind, Zustand |
| Backend | Node.js, Express, Fastify, JWT, Zod |
| Database | PostgreSQL, MongoDB, Prisma, Redis |
| DevOps | Vercel, Docker, GitHub Actions |

**هيكل المجلدات:**
```
Frontend: app/ components/ lib/ hooks/ types/ styles/
Backend:  routes/ controllers/ models/ middleware/ services/
```

**المخرجات:** هيكل الملفات + كود كامل + dependencies + env vars + تعليمات الإعداد

---

## 3. التصميم

### UI/UX Designer
**المسار:** `.claude/skills/ui-ux-designer/SKILL.md`
**التشغيل:** تصميم واجهات / wireframes / design systems / accessibility / user research

خبير تصميم UI/UX متخصص في Design Systems وتصميم Accessibility-first.

**القدرات الرئيسية:**
- **Design Systems** — Atomic design, Design tokens, Figma Variables, Component libraries
- **User Research** — Interviews, Usability testing, A/B testing, Journey mapping
- **Accessibility** — WCAG 2.1/2.2 AA/AAA, Color contrast, Screen readers, Keyboard nav
- **Information Architecture** — Site mapping, Navigation hierarchy, Content strategy
- **Visual Design** — Typography, Color theory, Grid systems, Iconography
- **Interaction Design** — Micro-interactions, State management, Error handling, Prototyping

**نهج العمل:**
1. بحث احتياجات المستخدم
2. تصميم منهجي بالـ tokens
3. إعطاء الأولوية لـ Accessibility
4. توثيق قرارات التصميم
5. التعاون مع المطورين
6. اختبار وتكرار

---

## ملخص سريع

| السكيل | الفئة | متى تستخدمه |
|--------|-------|-------------|
| Project Planner | تخطيط | بداية أي مشروع جديد |
| Prompt Blueprint | تخطيط | قبل بناء شيء معقد |
| Prompt Discovery | تخطيط | عندما تكون المتطلبات ضبابية |
| Fullstack Developer | تطوير | بناء تطبيقات ويب كاملة |
| UI/UX Designer | تصميم | تصميم الواجهات والتجارب |
