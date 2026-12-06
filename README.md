<div align="center">

# 👋 Hi, I'm Ahmed Elkomy

**Full-Stack & Backend Developer** · SaaS platforms · Management systems · Real-time backends

I build robust, scalable and maintainable products, from the database to the admin panel to the mobile API.

[![GitHub](https://img.shields.io/badge/GitHub-drelkomy-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/drelkomy)
[![Email](https://img.shields.io/badge/Email-contact@drkomy.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contact@drkomy.com)

</div>

---

## 🛠️ Tech Stack

**Backend**
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Livewire](https://img.shields.io/badge/Livewire-FB70A9?style=flat-square&logo=livewire&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Fiber](https://img.shields.io/badge/Fiber-00ACD7?style=flat-square&logo=go&logoColor=white)
![Filament](https://img.shields.io/badge/Filament-FDAE4B?style=flat-square&logo=laravel&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-555555?style=flat-square&logo=fastapi&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-010101?style=flat-square&logo=socketdotio&logoColor=white)

**Frontend**
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![htmx](https://img.shields.io/badge/htmx-3366CC?style=flat-square&logo=htmx&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

**Databases & Caching**
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**DevOps & Tools**
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Coolify](https://img.shields.io/badge/Coolify-6B16ED?style=flat-square&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)

---

## 🚀 Projects

> 🔒 = private repository (client work). 🌍 = live in production. 🤝 = built with a team.

### 🎲 El Lamma: real-time multiplayer games platform · 🔒 🌍
Server-authoritative backend for nine multiplayer games (Ludo, Chess, Egyptian Dominoes, Snakes & Ladders, party games and more).
Go modular monolith on Fiber with WebSockets, PostgreSQL, Redis and FCM push. It includes guest identity with rotating refresh sessions, live rooms and matches, and an admin panel built with Tailwind + htmx (staff roles and permissions, player moderation, reports). Ships as a Docker image with Prometheus metrics.
`Go` `Fiber` `WebSockets` `PostgreSQL` `Redis` `Docker` · 🔗 [ellamagame.com](https://ellamagame.com/)

### 🚗 Makanak (مكانك): cars & mobiles marketplace · 🔒 🌍
Classifieds marketplace for new and used cars and mobiles in Egypt. Free unlimited posting with paid per-listing promotion, saved searches, favorites, comparison, seller reports and moderation, payment gateways and refunds. An AI shopping assistant (n8n agent + Gemini) answers questions from the real inventory through a dedicated agent API. Built for scale: cursor pagination everywhere, a strict zero-N+1 query budget, per-route rate limits and S3 media.
`Laravel 13` `Livewire` `Sanctum` `MariaDB` `Redis` `S3` `Tailwind` `AI Agent` · 🔗 [makankstore.com](https://makankstore.com/)

### 🧾 Al-Tajir (التاجر): POS & business management · 🔒
Point-of-sale and ERP backend in Go: sales, purchases, warehouses and branches, suppliers and customers, installments, expenses, damages, offers, loyalty points, service bookings, delivery areas and licensing. It has a JWT-authenticated REST API with Casbin role-based access and a web dashboard.
`Go` `Gin` `GORM` `Casbin` `JWT` `SQLite` `Docker`

### 💇 Dallik: salon booking & management (KSA) · 🔒 🌍
A full beauty-salon booking and management system: shops, services, staff, working hours, reservations, offers and discounts, packages and subscriptions, payments, ratings and a blog. It comes with a Filament admin panel with calendars and charts, Firebase notifications, PDF invoices and mobile APIs.
`Laravel` `Filament` `Livewire` `Sanctum` `Firebase` `Tailwind` · 🔗 [dallik.com](https://www.dallik.com/)

### ⚖️ Beit Al Thiqa: law firm platform · 🔒 🌍
A multilingual (AR/EN) law-firm website: services, cases, consultations and online appointment booking, staff, job applications, client opinions and a blog. It includes a Filament admin panel with roles and permissions, and SEO sitemaps.
`Laravel` `Filament` `Livewire` `Tailwind` `Localization` · 🔗 [beitalthiqa.com](https://www.beitalthiqa.com/)

### 🏛️ Armenza: interior & architectural design studio · 🔒 🌍
A multilingual website for an interior and architectural design studio: project portfolio by category, services, consultation and reservation requests, careers and a blog, with themeable designs. It has a Filament admin panel and ships as a single-container Docker image (Nginx + PHP-FPM + Supervisor for queues and the scheduler).
`Laravel` `Filament` `Livewire` `Tailwind` `Alpine.js` `Docker` · 🔗 [armenza.com.tr](https://armenza.com.tr/)

### 🦷 Specialized Medical Center: dental & dermatology clinic · 🔒
A bilingual (AR/EN) clinic website for dental cosmetics, implants, orthodontics, dermatology and laser treatments. It has doctor profiles, services by category, before/after cases, patient reviews, a medical blog, and appointment booking through WhatsApp or a phone call. It includes an admin dashboard with roles and permissions, translatable content, leads, visitor analytics and SEO (meta, redirects, sitemaps).
`Laravel 13` `Livewire 4` `Tailwind` `Alpine.js` `Spatie` `Docker`

### 🏢 Elboraq: consulting & investment company (Egypt / KSA) · 🔒 🌍
A consulting company website with services, investment opportunities, trainings, appointments and job applications, reviews, comments and a blog, plus IP blocking. It has a Bootstrap (RTL) frontend and an AdminLTE + Tailwind admin panel with Vue components.
`Laravel` `Livewire` `Vue` `Bootstrap` `Tailwind` · 🔗 [elporaq.com](https://elporaq.com/)

### 🏠 Real Estate Platform: property listings (in progress)
A real-estate platform designed as a modular monolith: agencies and agents, properties and listings (sale/rent) with a publication workflow, locations, media, leads, viewings, favorites and moderation.
`Laravel` `Livewire` `Tailwind` `Redis` `Docker` · 📂 [repo](https://github.com/drelkomy/real-estate-platform)

### 📋 Moezez: company task management · 🌍
A task management system for companies, with a Filament admin panel, mobile apps and REST APIs.
`Laravel` `Vue` `REST APIs` · 🔗 [moezez.com](https://moezez.com/admin)

### 🏢 GetZone: software & digital solutions company portfolio · 🔒
A bilingual (AR/EN) corporate website for a tech agency: services, projects and a portfolio by category and type, products, clients, team members, testimonials, a process timeline, careers with job applications, and a blog with comments, likes and tags. It includes a Livewire admin dashboard with roles and permissions, editable home sections, leads and contact replies by email, visitor analytics and a full SEO toolkit (meta, redirects, sitemaps).
`Laravel 13` `Livewire 4` `Tailwind` `Alpine.js` `Docker`

---

## 🤝 Collaborative Projects

### 🏨 Tit4Booking: hotel booking & affiliate meta-search platform · 🔒 🌍 🤝
A bilingual (AR/EN) hotel booking platform for the UAE, the GCC and the Arab world. It combines affiliate deep-link redirection to global providers with direct wholesale rates and a dynamic markup. Features include hotels, room types and rates, provider mapping, click and conversion tracking, affiliate profiles with wallets, payouts and payment links, price alerts, favorites, a blog and an SEO toolkit.
`Laravel` `Livewire` `Tailwind` `Alpine.js` `Spatie` `Docker` · 🔗 [tit4booking.com](https://tit4booking.com/)

### 🦆 9DUCKS: multi-tenant digital store & agents platform · 🔒 🌍 🤝
A wholesale marketplace where agents get their own sub-store with a custom domain, store templates and subscription plans. It has supplier products and per-store pricing, quick orders, agent tiers and credit limits, wallets with deposits, recharge and payouts, multiple payment gateways, coupons, reviews, merchant webhooks and an API-key system. Real-time updates run over Laravel Reverb.
`Laravel` `Livewire` `Reverb` `Sanctum` `Tailwind` `Redis` `Docker` · 🔗 [9ducks.com](https://9ducks.com/)

### 📈 Go-CRM: multi-tenant SaaS CRM for marketing agencies · 🔒 🤝
A SaaS CRM for digital-marketing agencies to manage operations, contacts, deals and platform accounts. It includes an AI engine and offline-first PWA sync. Built as a modular monolith with clean architecture (DTOs, handlers, services, repositories) and strict tenant isolation, with background workers.
`Go` `Fiber` `GORM` `MySQL` `JWT` `PWA` `Docker`

### 📱 ParentEye: live screen-sharing Android app · 🤝
A native Android app that shares the phone's whole screen to any browser through a one-time link. It works over the internet through a Cloudflare Worker relay, or locally on the same Wi-Fi. Viewers need no account and nothing is recorded. Published on Google Play with AdMob monetization.
`Kotlin` `Jetpack Compose` `Cloudflare Workers` `AdMob`

---

## 📦 Open Source

| Repository | Description | Tech |
| --- | --- | --- |
| [**laravel-otp**](https://github.com/drelkomy/laravel-otp) | Production-ready OTP verification package for Laravel. Queued emails, hashed codes, expiry, attempt limits, resend throttling, replay protection, an `OtpRule` validation rule and events. Docs in English and Arabic. | `PHP` `Laravel` |
| [**real-estate-platform**](https://github.com/drelkomy/real-estate-platform) | Real-estate listings platform (in progress). | `Laravel` `Livewire` |

---

## 📊 GitHub Stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=drelkomy&show_icons=true&count_private=true&hide_border=true&theme=transparent" alt="GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=drelkomy&layout=compact&hide_border=true&theme=transparent" alt="Top languages" />

</div>

---

## 💡 About Me

- 🏗️ I build **real-world products** on clean architecture: modular monoliths, typed configuration, fail-closed defaults.
- ⚡ I focus on **scalable APIs**, **real-time systems** and **efficient backends** in Laravel and Go.
- 🎨 I care about **UI/UX**: admin panels people actually enjoy using.
- 🌍 I ship **multilingual (Arabic / English)** products for Egypt and Saudi Arabia.
- 📚 I'm always learning new frameworks and tools.

> "Code is like humor. When you have to explain it, it's bad." — Cory House

<div align="center">

Thanks for visiting! 🚀

</div>
