# Simple Website Template

A white-label, fully customisable e-commerce website template powered by React, TypeScript, Firebase, and Vite.

**Built by [Penny Wise I.T](https://pennywiseit.com.au)**

## Features

### Included (Standard Template)
- **Beautiful Storefront** — Hero section, product grid, category browsing, product detail pages
- **Shopping Cart & Checkout** — Full cart with Square payments integration
- **Customer Accounts** — Google sign-in via Firebase Auth
- **Admin Dashboard** — Orders, inventory, customers, inbox, CMS content editor
- **Contact Form** — Customer enquiries with admin inbox
- **Responsive Design** — Mobile-first with Tailwind CSS
- **PWA Support** — Installable as a native app
- **CMS** — Full content management for branding, images, text, and site settings
- **Email Notifications** — Order confirmations and admin alerts
- **GST/Tax Support** — Configurable tax rates

### Premium Add-On: SocialAI Studio ($29/month)
- **AI Content Generator** — Create platform-optimised posts for Facebook & Instagram
- **AI Image Creation** — Generate marketing visuals powered by Google Gemini
- **Smart Scheduler** — Auto-plan content calendars with algorithm-optimal timing
- **Performance Insights** — AI-powered recommendations for growth
- **Topic Research** — AI assistant for trending topics in your industry
- **Multi-Platform Publishing** — Facebook & Instagram support

## Quick Start

```bash
npm install
npm run dev
```

## Configuration

1. Open the admin panel at `/#/admin/login`
2. Default admin password: `admin`
3. Go to **Settings** to configure:
   - Firebase (required for cloud storage & auth)
   - Square payments
   - Email notifications
   - Shipping & tax settings
4. Go to **Content** (CMS) to customise your branding, images, and text

## SocialAI Activation

1. Purchase a SocialAI license from [Penny Wise I.T Marketplace](https://pennywiseit.com.au/marketplace)
2. In the admin panel, click **SocialAI** in the sidebar
3. Enter your license key (format: `PWIT-SAI-XXXX-XXXX-XXXX`)
4. Configure your Gemini API key in SocialAI settings

## Tech Stack

- **Frontend:** React 19, TypeScript, Tailwind CSS
- **Build:** Vite 6
- **Backend:** Firebase (Firestore + Auth)
- **Payments:** Square Web Payments SDK
- **AI:** Google Gemini 2.5
- **Icons:** Lucide React
- **Charts:** Recharts

## Deployment

Deploy to Vercel, Netlify, or any static hosting:

```bash
npm run build
# Upload the dist/ folder
```

## License

Proprietary — Penny Wise I.T. All rights reserved.