# Muhammed Amin — .NET Backend Engineer Portfolio

[![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?style=flat-square&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![C#](https://img.shields.io/badge/C%23-Backend-239120?style=flat-square&logo=csharp&logoColor=white)](https://learn.microsoft.com/en-us/dotnet/csharp/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)
[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)](https://www.rabbitmq.com/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io/)
[![Open to Opportunities](https://img.shields.io/badge/Open%20to-Europe%20%26%20GCC-34d399?style=flat-square)](#contact)

Personal portfolio website for **Muhammed Amin**, a Backend .NET Engineer based in Cairo, Egypt with **4 years** of experience shipping production-grade multi-tenant HR SaaS platforms, distributed messaging workflows, and payroll calculation engines.

> **Live site:** *(Add your GitHub Pages / Netlify / Vercel URL here after deploying)*

---

## Key Highlights

- **4 years** of production backend experience
- **7+ HR domain modules** shipped to enterprise clients
- **40% faster** report generation via asynchronous processing
- **3d → <1d** average bug fix time after migrating 4 legacy HR modules to Clean Architecture
- **40% xUnit test coverage** on core payroll and leave modules

---

## Portfolio Features

- **Dark / Light Mode:** Persisted theme toggle via `localStorage` with zero flash on reload.
- **Interactive Engineering Window:** Switches between an animated inline SVG architecture diagram and a copyable `Profile.cs` C# record.
- **Filterable Skills Matrix:** Category filters covering Backend, Architecture, Databases, Messaging, Auth & Testing, and DevOps / Frontend.
- **Project Case-Study Modals:** Accessible modals displaying architecture flow diagrams, engineering highlights, and tech tags for each project.
- **One-Click Copy Contact Cards:** Instant clipboard copy for email and phone with toast feedback.
- **Responsive, Accessible & Print-Friendly:** Mobile navigation drawer, keyboard/Escape modal handling, `prefers-reduced-motion` support, and a clean `@media print` stylesheet.

---

## Repository Structure

```text
.
├── index.html   # Main page markup and interactive scripts (rename from text.html for hosting)
├── style.css    # Theme variables, layout, responsive rules, and print styles (renamed from style.cs)
├── CV.pdf       # Downloadable resume linked from the hero CTA
└── README.md    # Project documentation
```

---

## Featured Projects

| Project | Summary | Core Stack |
|---|---|---|
| **Enterprise HR SaaS Platform** | Multi-tenant HR system handling payroll, attendance, leave management, and employee lifecycle at scale. | `.NET 8`, `ABP Framework`, `RabbitMQ`, `Redis`, `SQL Server` |
| **Attendance Management System** | Full-stack attendance request platform with role-based approval workflows and JWT auth. | `ASP.NET Core 8`, `Angular`, `EF Core`, `SQL Server`, `JWT` |
| **Payroll Calculation Engine** | High-throughput engine processing device transactions into attendance, overtime, absences, and salaries with policy-driven rules. | `.NET 8`, `SQL Server`, `Background Services`, `xUnit` |
| **Legacy HR Module Migration** | Modernized 4 legacy HR modules to Clean Architecture, cutting bug fix time from 3 days to under 1 day. | `Clean Architecture`, `ASP.NET Core`, `SQL Server` |

---

## Local Preview & Deployment

No build tools or package managers are required — it is pure HTML, CSS, and vanilla JavaScript.

1. **Run locally:** Open `index.html` (or `text.html`) directly in any modern browser, or serve the folder with VS Code Live Server.
2. **Make sure `style.css` and `CV.pdf`** sit in the same folder as your HTML file so styles and the **Download CV** button load properly.
3. **Deploy on GitHub Pages:**
   - Ensure the main HTML file is named `index.html` (required for the root URL).
   - Ensure the stylesheet is named `style.css` (not `style.cs`).
   - Go to **Settings → Pages → Build and deployment**, select your branch (e.g., `main`) and `/ (root)` folder, then save.

---

## Contact

- **Email:** [mohamed.amin9821@gmail.com](mailto:mohamed.amin9821@gmail.com)
- **Phone:** [+20 111 968 8714](tel:+201119688714)
- **LinkedIn:** [linkedin.com/in/mohamed-amin98](https://www.linkedin.com/in/mohamed-amin98)
- **GitHub:** [github.com/mamin98](https://github.com/mamin98)
