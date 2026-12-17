# Awesome-Partner-Accountant-Education

# Top Partner & Accountant Education Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Course Platforms, Membership Communities & Self-Hosted LMS Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Partner & Accountant Education**. These tools help accounting firms, partner networks, and professional educators deliver training, certifications, and continuing education—spanning all-in-one creator platforms (Kajabi, Teachable, Thinkific) and self-hosted LMS plugins that keep course data and revenue on your own infrastructure.

**Examples** include Sage Member Masterclass, Kajabi, Teachable, Thinkific, Podia, LearnWorlds, Mighty Networks, Circle, Skilljar, WorkRamp, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence**, concentrated in **WordPress LMS plugins** and **self-hosted platforms**. **LifterLMS** and **Masteriyo** are the most complete WordPress options—free cores with course builders, quizzes, certificates, and payment integrations. **TutorLoom** offers a multi-tenant Django/React platform for training institutes. **LearnHouse** and **VeoLMS** provide modern self-hosted alternatives with AGPL-3.0 licensing. The gap versus SaaS is **built-in marketing automation**—Kajabi's email funnels and landing pages have no open-source equivalent out of the box.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Kajabi](https://kajabi.com/)**  
  Premium all-in-one creator platform combining course hosting, email marketing, landing pages, and sales funnels in one login . **No platform cut on sales through Kajabi Payments** (card processing 2.9% + $0.30 still applies) . **Pricing**: Basic at **$143/month billed annually**; Pro at **$399/month annually** ($499 month-to-month) . **Best for**: established course sellers who want marketing and course delivery in one system; overbuilt for a simple course .

- **[Teachable](https://teachable.com/)**  
  Fastest route to a branded course with native iOS and Android apps on every plan . **Pricing**: Starter at **$29/month billed annually** with a **7.5% transaction fee**; Builder at **$69/month** with **0% platform fee** . Includes built-in email marketing, upsells, order bumps, and cart recovery; community starts on Builder . **Best for**: beginners who want the simplest path from "I have a course" to "someone bought it" .

- **[Thinkific](https://thinkific.com/)**  
  Course-first platform with **0% fees on every plan**—the monthly price is the whole platform cost . Supports structured curriculum, completion certificates, a free tier, and payments from learners in 100+ countries . **Pricing**: Start at **$82/month billed annually** (up to $374/month for Expand) . **Limitation**: SCORM support limited to Plus plan; branded mobile app is a **$199/month add-on** . **Best for**: creators with high sales volume who want predictable costs and structured course delivery .

- **[Podia](https://podia.com/)**  
  Simple all-in-one storefront for courses, digital downloads, coaching, events, communities, and websites . **Pricing**: Mover at **$42/month billed annually** with a **5% platform transaction fee**; Shaker at **$75/month** with **0% fee** . **Trade-off**: At $2,000 in monthly sales, a 5% Mover fee equals $100 before payment processing . **Best for**: solopreneurs diversifying beyond courses who want an eventual exit route .

- **[LearnWorlds](https://learnworlds.com/)**  
  Interactive, branded academy platform designed for engaging learning experiences and white-label academies . **Caveat**: Comparison data reports a per-enrollment Starter fee; verify current pricing and payment requirements . **Best for**: organizations wanting interactive learning with professional structure .

- **[Mighty Networks](https://mightynetworks.com/)**  
  Community-led course platform combining memberships, courses, and community in one space. **Best for**: creators who want community and content together rather than a standalone course catalog.

- **[Circle](https://circle.so/)**  
  Community platform with course hosting, discussions, and memberships. **Best for**: creators prioritizing community engagement alongside course delivery.

- **[Skilljar](https://skilljar.com/)**  
  Customer education and training platform for B2B and enterprise use cases. **Best for**: companies delivering external customer and partner training at scale.

- **[WorkRamp](https://workramp.com/)**  
  Learning and training platform for employee onboarding, compliance, and customer education. **Best for**: enterprises needing structured training with reporting and compliance tracking.

## Open-Source GitHub Projects

- **[LifterLMS](https://github.com/gocodebox/lifterlms)**  
  The most established open-source WordPress LMS plugin—**free and open source core** with no limits on courses, memberships, enrollments, or earnings . **Features**: structured courses with sections/lessons/quizzes, prerequisites, quiz time limits, multiple instructors, group enrollments, certificates, achievements, and student dashboards . **Payment options**: built-in checkout with Stripe/PayPal add-ons, or WooCommerce extension . **Premium add-ons** for advanced ecommerce, assignments, groups, social learning, private coaching, advanced video, PDFs, and continuing education . Works with modern WordPress themes, Block Editor, and page builders (Elementor, Beaver Builder, Divi) . **Best for**: course creators and organizations wanting a complete WordPress LMS with no platform fees based on courses, students, or revenue.

- **[Masteriyo LMS](https://github.com/masteriyo/masteriyo)**  
  Free WordPress LMS plugin with **built-in payments, quizzes, and certificates—no WooCommerce required** . **Features**: drag-and-drop course builder, unlimited courses/lessons/quizzes, **SCORM-compliant** import, **H5P support**, content drip, prerequisites, certificate builder with QR validation, quiz time limits and randomized questions, gradebook, and AI course generation via OpenAI ChatGPT . **Payment gateways**: Stripe, PayPal, Mollie, Lemon Squeezy, Razorpay . **Migration tool** imports courses, quizzes, orders, and student data from TutorLMS, LifterLMS, LearnPress, LearnDash, MasterStudy—and positions itself as a self-hosted alternative to Kajabi, Teachable, Thinkific, or Podia . **Best for**: educators wanting a feature-rich, self-hosted WordPress LMS with built-in monetization and no platform commissions.

- **[TutorLoom](https://github.com/pacewisdomhq/TutorLoom)**  
  Self-hosted, **multi-tenant LMS** (Apache-2.0) for training institutes and teams . **Architecture**: Django 6 REST API, React 19/TypeScript frontend, Flutter mobile app (Android/iOS) . **Features**: structured course builder (levels, chapters, steps, prerequisites), batches and bulk onboarding via CSV/Excel, grading queue with scores and written feedback, guided learner roadmap with points and levels, PDF certificates, and documented REST API (OpenAPI 3, JWT auth) . **Community edition** is free and open source; Enterprise adds coding questions with AI test cases, course import/export, drip release, Super Admin console, and audit logs . **Best for**: training institutes wanting multi-tenant isolation and a documented API for integrations.

- **[LearnHouse](https://github.com/learnhouse/learnhouse)**  
  Next-gen open-source learning platform (AGPL-3.0) with **courses, Notion-like block editor, collections, assignments, discussions, podcasts, analytics, AI-generated interactive elements, and real code execution with auto-grading in 30+ languages** . **Enterprise features** (separate license): payments with no fees, SSO, and multi-org support . **Deployment**: official CLI (`npx learnhouse@latest setup`) handles self-hosting, updates, backups, and local development . **Best for**: educators wanting a modern, full-featured platform with code-execution capabilities and a CLI-driven self-hosting experience.

- **[VeoLMS](https://github.com/veolms/veolms)**  
  Open-source, self-hostable LMS (AGPL-3.0) for educators, creators, and organizations . **Features**: course creation with sections/lessons, video lessons and quizzes, discussions, notes, notifications, user/staff permissions, payments, and coupons . **Architecture**: React frontend, Fastify API, shared packages . **Best for**: educators wanting a clean, AGPL-licensed platform they can self-host and adapt.

### Additional Strong Open-Source Options

- **SkillTriks** — WordPress LMS plugin (100% self-hosted) with course builder, progress tracking, skill gap assessment, role-based access (Learner, Mentor, Reviewer, Admin), and certifications. Positions itself as a Learning Experience Platform (LXP) focused on learner engagement and skill development rather than only course management .
- **LearnIQ** — Open-source, containerized full-stack LMS with a **built-in Online Judge** for coding education. Features batch-based visibility for mixed-ability classrooms, work-stealing container scheduler for sandboxed Docker containers, and real-time submission pipeline with <50ms broadcast latency. Designed for **1000+ concurrent users** with Docker Compose scaling . **Best for**: coding bootcamps and programming courses needing integrated code grading.

**Frameworks for building custom systems**: For **WordPress-based course businesses**, **LifterLMS** (free core, no limits) or **Masteriyo** (built-in payments, SCORM/H5P, AI course generation) are the most complete options . For **multi-tenant training institutes**, **TutorLoom** provides Django/React/Flutter with batch management and documented REST API . For **modern self-hosted platforms with code execution**, **LearnHouse** offers Notion-like editing and auto-grading in 30+ languages . For **coding education with integrated judging**, **LearnIQ** provides a built-in Online Judge with container scheduling . None match Kajabi's built-in email marketing and sales funnels—open-source gives you course delivery and monetization, not the marketing automation layer.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Course delivery vs. marketing automation are distinct**: Kajabi bundles course hosting with email marketing, landing pages, and sales funnels . Open-source LMS projects (LifterLMS, Masteriyo, TutorLoom) provide **course delivery and monetization** but not built-in funnel builders or email automation—you integrate separate marketing tools .
- **Transaction fees vary significantly**: Teachable Starter takes **7.5%** per sale; Podia Mover takes **5%**; Thinkific takes **0% on every plan** . Model fees against your expected sales volume, not just the monthly price .
- **Open-source LMS plugins require WordPress operations**: LifterLMS, Masteriyo, and SkillTriks run on WordPress—you manage hosting, updates, security, and plugin conflicts. Self-hosted platforms (TutorLoom, LearnHouse, VeoLMS) require server management and database administration.
- **Licensing varies**: LifterLMS and Masteriyo are GPL (WordPress ecosystem) . TutorLoom is Apache-2.0 . LearnHouse and VeoLMS are AGPL-3.0 with separate Enterprise licenses for commercial features . Verify compatibility before embedding in commercial products.

---

**Made for accounting firms, partner networks, and educators evaluating course platforms and self-hosted LMS infrastructure.**  
Let's make partner and accountant education more open, fee-transparent, and operationally honest.
