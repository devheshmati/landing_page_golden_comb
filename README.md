<div align="center">

# 🍯 Golden Comb

### Premium Raw & Organic Honey — Landing Page

A modern, motion-rich landing page for **Golden Comb**, a premium honey brand selling 100% raw, unfiltered, organic honey — sourced directly from beekeepers with full lab-verified transparency.

**Built with Nuxt 4 · Vue 3 · TypeScript · Tailwind CSS v4 · GSAP · Lenis**

[![Live Demo](https://img.shields.io/badge/Live_Demo-landing--page--golden--comb.vercel.app-F59E0B?style=for-the-badge&logo=vercel&logoColor=white)](https://landing-page-golden-comb.vercel.app/)

[![Nuxt](https://img.shields.io/badge/Nuxt-4-00DC82?style=for-the-badge&logo=nuxt.js&logoColor=white)](https://nuxt.com)
[![Vue.js](https://img.shields.io/badge/Vue-3-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white)](https://vuejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
[![GSAP](https://img.shields.io/badge/GSAP-3-88CE02?style=for-the-badge&logo=greensock&logoColor=white)](https://gsap.com)

</div>

---

## 🎬 Demo

**🔗 Live:** [https://landing-page-golden-comb.vercel.app/](https://landing-page-golden-comb.vercel.app/)

# example 1
<video src="https://github.com/devheshmati/landing_page_golden_comb/blob/main/showcase/showcase1_with_music.mp4" width="320" height="240" controls></video>

#example 2
[![Watch demo video]](https://github.com/devheshmati/landing_page_golden_comb/blob/main/showcase/showcase1_with_music.mp4)

#example 3
<video src="https://github.com/devheshmati/landing_page_golden_comb/blob/main/showcase/showcase1_with_music.mp4" controls>


> 🎥 If the player above does not load, watch the full walkthrough directly: [`showcase/showcase1_with_music.mp4`](./showcase/showcase1_with_music.mp4)

---

## 📖 Overview

**Golden Comb** is a single-page marketing site crafted to feel **premium, natural, and trustworthy**. Every design decision — from the amber color palette to the buttery-smooth scroll animations — was made to translate the brand's core promise into a conversion-focused experience:

> *"Raw, unfiltered, organic honey straight from the beekeeper — with full lab-test transparency."*

This is a **complete, production-ready landing page**, not a tutorial project. It includes a documented design system, an animation architecture, a working contact form with server-side validation, and is deployed live on Vercel.

---

## ✨ Highlights

- 🎨 **Design-system-driven** — color palette, typography, spacing, shadows and radii are all defined in a single source of truth (`system_design.txt`)
- ⚡ **Motion-driven storytelling** — GSAP with `ScrollTrigger` and Lenis for smooth, scroll-triggered reveals
- 🧩 **Component-driven architecture** — every section is a self-contained, reusable Vue component
- ✉️ **Working contact form** — Zod validation on the client + Nodemailer email delivery on the server
- 🌍 **SSR + SEO-ready** — proper meta tags, semantic HTML, server-side rendering
- 🚀 **Deployed on Vercel** — global CDN, auto-deploy on push
- 📱 **Fully responsive** — mobile, tablet, and desktop breakpoints
- ♿ **Accessibility-conscious** — semantic markup, focus states, ARIA where needed

---

## 🛠 Tech Stack

| Category           | Technology |
|--------------------|------------|
| **Framework**      | [Nuxt 4](https://nuxt.com) (SSR / SSG) |
| **UI Layer**       | [Vue 3](https://vuejs.org) with `<script setup>` |
| **Language**       | [TypeScript](https://www.typescriptlang.org) (strict mode) |
| **Styling**        | [Tailwind CSS v4](https://tailwindcss.com) (Vite plugin) |
| **Animation**      | [GSAP 3](https://gsap.com) + `ScrollTrigger` |
| **Smooth Scroll**  | [Lenis](https://github.com/darkroomengineering/lenis) |
| **Vector Motion**  | [Lottie](https://lottiefiles.com) via `nuxt-lottie` |
| **Form Validation**| [Zod](https://zod.dev) |
| **Email**          | [Nodemailer](https://nodemailer.com) |
| **Icons**          | `@nuxt/icon` |
| **Images**         | `@nuxt/image` |
| **Notifications**  | `@nuxtjs/notify` |
| **Deployment**     | [Vercel](https://vercel.com) |

---

## 🎨 Design System

All design tokens live in [`system_design.txt`](./system_design.txt) — a single reference that keeps colors, typography, spacing, and component radii consistent across the entire site.

| Token             | Value |
|-------------------|-------|
| **Primary color** | `#F59E0B` (Amber) |
| **Trust green**   | `#15803D` |
| **Heading font**  | Plus Jakarta Sans |
| **Body font**     | Vazirmatn |
| **Container**     | `1280px` |
| **Grid**          | 12 columns |

---

## 📁 Project Structure

```
.
├── frontend/                     # Nuxt 4 application
│   ├── app/
│   │   ├── pages/                # Route pages: index, about, contact, privacy
│   │   ├── components/           # Reusable UI: globals, sections, svgs, ui
│   │   ├── composables/          # Shared reactive logic
│   │   ├── layouts/              # Page layouts
│   │   └── middleware/           # Route middleware
│   ├── server/
│   │   └── api/
│   │       └── contact.post.ts   # Contact form → email endpoint
│   ├── public/                   # Static assets
│   └── nuxt.config.ts            # Nuxt configuration
├── showcase/
│   └── showcase1_with_music.mp4  # Full walkthrough video
├── system_design.txt             # Design tokens & wireframes
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** ≥ 20
- Any package manager (`npm`, `pnpm`, or `yarn`)
- A Gmail account with an **App Password** (for the contact form)

### 1. Clone the repository

```bash
git clone https://github.com/devheshmati/landing_page_golden_comb.git
cd landing_page_golden_comb/frontend
```

### 2. Install dependencies

```bash
npm install
# or
pnpm install
```

### 3. Configure environment variables

Create a `.env` file inside `frontend/`:

```env
GMAIL_APP_PASSWORD=your_gmail_app_password_here
```

> 💡 Generate a Gmail App Password at [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords).

### 4. Run the dev server

```bash
npm run dev
```

The app will be available at **http://localhost:3000**.

### 5. Build for production

```bash
npm run build
npm run preview
```

---

## ☁️ Deployment

This project is deployed on **Vercel** and auto-deploys on every push to `main`.

To deploy your own copy:

1. Fork this repository
2. Import the fork into Vercel
3. Set the **Root Directory** to `frontend`
4. Add `GMAIL_APP_PASSWORD` to the environment variables
5. Deploy 🎉

---

## 📬 Contact

**Heshmatollah — Frontend Developer**

[![GitHub](https://img.shields.io/badge/GitHub-devheshmati-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/devheshmati)

---

## 📄 License

This project is open-source and available under the [MIT License](./LICENSE).
