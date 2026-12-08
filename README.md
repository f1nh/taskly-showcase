# Taskly · تاسكلي

**An Arabic marketplace for freelancers who get work done with AI.**
Clients browse services in content, media and programming, see which AI tools each freelancer uses before ordering, and follow the order through delivery, revisions and review.

**Live demo:** [taskly-smoky-one.vercel.app](https://taskly-smoky-one.vercel.app)

> The source code is private because Taskly is an ongoing product. A code walkthrough is available on request.

---

## Screenshots

| Home | Services |
| --- | --- |
| ![Home page](screenshots/home.png) | ![Browse services](screenshots/services.png) |
| **Service page: AI tools and workflow** | **Custom requests with sealed offers** |
| ![Service page](screenshots/service.png) | ![Custom requests](screenshots/requests.png) |

---

## Features

- Fixed-price services, each showing the AI tools and workflow behind it.
- Verification badges for freelancers, with verified freelancers listed first.
- Full order flow: ordering, delivery, revision requests, completion and reviews.
- Custom requests where only verified freelancers can send sealed offers.
- Fully Arabic, right-to-left interface with light and dark themes.

## Tech stack

| Layer | Technology |
| --- | --- |
| Front end | Next.js 16 (App Router, Server Components, Server Actions), TypeScript, Tailwind CSS, shadcn/ui |
| Back end | Supabase: PostgreSQL, Auth, Row Level Security |
| Hosting | Vercel and Supabase, in the same region |

## Architecture

```mermaid
flowchart LR
    U[Browser] --> N[Next.js<br/>Server Components and Server Actions]
    N --> DB[(PostgreSQL<br/>Row Level Security)]
    N -.-> AU[Supabase Auth]
```

## Engineering highlights

- **Security enforced in the database, not only the UI:** Row Level Security on every table, and database triggers that validate prices, fees and order states.
- **53 automated security tests** that run as real user roles and roll back after each run.
- **Roughly halved response times** by hosting the app in the same region as the database.
- **No secret keys** in the code or the hosting environment.

---

## Author

**Fahad Almutairi** · Full-Stack Developer
[LinkedIn](https://linkedin.com/in/fahad-almutairi-dev) · [GitHub](https://github.com/f1nh)

© 2026 Fahad Almutairi. All rights reserved.
