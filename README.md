# Eisa Ibrahem

**Full-stack engineer · TypeScript, Next.js, NestJS · Arabic-first products.**

I build web products end to end: the interface people actually use, and the API behind it. Four years of it, most of them on Arabic-first applications where RTL, typography and text search are the product, not a translation pass at the end.

- 🌍 Egypt · working remotely
- 🧱 Currently deep in multi-tenant SaaS, dashboards that hold a lot of data, and static sites that cost nothing to run
- 🎬 I also teach web development in Arabic on YouTube
- 📫 [eisaokh@gmail.com](mailto:eisaokh@gmail.com) · [Portfolio](https://eisa-s-portfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/eisa-ibrahem-9091a41ab)

---

### What I build

**Products, not demos.** Teacher Board is a full Arabic whiteboard for Quran teachers, Excalidraw under a custom toolbar, Quran cards embedded in the canvas, a tajweed lab, a kid mode. It runs offline-ish, caches the mushaf in IndexedDB, and has no sign-up wall.

**Platforms with tenants.** Ei-Stores serves four products on four subdomains from one Next.js app: a super-admin console, a merchant inventory and POS portal, a storefront per tenant, and the marketing site, tenant isolation enforced at the edge in middleware.

**Content sites that maintain themselves.** The Sheikh Al-Shaabany site is a fully static export of 699 lessons, 38 series and 36 books, kept current by a GitHub Action that syncs his YouTube channel twice a day, normalises Arabic text for search, and gates the build on a typecheck.

**Dashboards people work in all day.** School management, cooking-school operations, admissions, dense tables, server-driven filters, role-aware routes, and Redux domains that follow one convention so the codebase stays navigable at thirty modules.

### Selected work

| Project | What it is | Stack |
| --- | --- | --- |
| [Teacher Board](https://teacher-board-seven.vercel.app/ar) | Arabic interactive whiteboard for Quran teachers: mushaf cards, tajweed lab, tahajji, makharij atlas | Next.js 16 · Excalidraw · Redux Toolkit · Tailwind v4 · IndexedDB |
| [Shaikh Al-Shaabany](https://shaabany-website.vercel.app) | Bilingual catalogue of a scholar's lessons, series and books, statically exported | Next.js static export · TypeScript · GitHub Actions |
| Ei-Stores | Multi-tenant store + inventory + POS platform on subdomains | Next.js 16 · Supabase · Cloudflare Workers · Redux |
| The Cooking School | Storefront and admin back office for a cooking academy | Next.js 16 · Redux Toolkit · TanStack Table |
| Taqdum Admissions | Multi-role admissions platform: parents, school admins, sales | Next.js 16 · Redux Toolkit · react-hook-form |
| [fullstack-e-commerce](https://github.com/eisaibrahem/fullstack-e-commerce) | Open reference build: NestJS + Prisma API with a Next.js storefront | NestJS · Prisma · PostgreSQL · Next.js |

### Stack

```
Languages     TypeScript, JavaScript, SQL
Frontend      React 19, Next.js (App Router), Tailwind CSS v4, shadcn/Radix,
              Redux Toolkit, TanStack Table, react-hook-form + zod, Framer Motion
Backend       NestJS, Prisma, PostgreSQL, Supabase, JWT auth, REST, Swagger
Platforms     Vercel, Cloudflare Workers (OpenNext), Docker, GitHub Actions
Quality       Vitest, ESLint, strict TypeScript, CI on every push
```

---

<div dir="rtl">

### بالعربي

مهندس ويب متكامل، بشتغل بـ TypeScript و Next.js و NestJS. معظم شغلي منتجات عربية: السبورة التفاعلية لمعلّم القرآن، وموقع الشيخ الشعباني، ومنصة إيزاستور للمخازن والمتاجر، ولوحات تحكم لإدارة المدارس وأكاديميات الطهي والقبول والتقديم.

بيهمني إن المنتج يبقى سريع وشغّال على نت ضعيف، والواجهة العربية تطلع صح من الأول, مش ترجمة على الآخر.

لو عندك مشروع محتاج حد يبنيه من الأول للآخر أو يظبط اللي موجود: [كلمني](mailto:eisaokh@gmail.com).

</div>
