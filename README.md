# VoteGuard Landing Page - Backup

This directory contains the **VoteGuard landing page** that was created to showcase all features of the blockchain voting system.

## Overview

The landing page was removed from the main application (`/Users/mouniksai/Documents/cloud-frontend/app/page.js`) to maintain a simple login redirect flow for the actual voting application.

## Features Showcased

The landing page highlights:

- **Blockchain-Powered Security** - Ethereum Sepolia integration
- **End-to-End Encryption** - AES-256-CBC encryption
- **Biometric Verification** - Face recognition and fingerprint authentication
- **Real-Time Monitoring** - Observer dashboard with live election statistics
- **Public Verification Portal** - No-login receipt verification
- **DDoS Protection** - Rate limiting middleware
- **Multi-Stakeholder Support** - Voters, observers, admins, auditors

## Quick Access Cards

1. **Voter Portal** - `/login` (requires authentication)
2. **Observer Dashboard** - `/observer/dashboard` (NEW feature)
3. **Public Verification** - `/public/verify` (PUBLIC access, no login needed)

## File Structure

```
VoteGuard-LandingPage-Backup/
├── landing-page.js       # Full React component with Framer Motion animations
└── README.md             # This file
```

## Usage

To use this landing page:

1. **Copy to Next.js project:**

   ```bash
   cp landing-page.js <your-nextjs-project>/app/page.js
   ```

2. **Ensure dependencies are installed:**

   ```bash
   npm install framer-motion lucide-react
   ```

3. **Required packages:**
   - `framer-motion` - For animations
   - `lucide-react` - For icons
   - `next/navigation` - For routing (built-in Next.js)

## Technologies Used

- **React 18+** with Next.js 14 App Router
- **Framer Motion** for smooth animations
- **Lucide React** for icons
- **Tailwind CSS** for styling
- **Client-side rendering** (`'use client'` directive)

## Design Features

- Animated gradient backgrounds with blur effects
- Interactive feature cards with hover states
- Auto-rotating feature showcase (3-second intervals)
- Responsive grid layouts (mobile, tablet, desktop)
- Glassmorphism design with backdrop blur
- Gradient-based color scheme (blue, purple, emerald)
- NEW and PUBLIC badges for special features

## Integration Points

The landing page integrates with:

- `/login` - Main authentication page
- `/observer/dashboard` - Observer monitoring interface
- `/public/verify` - Public verification portal

## Original Location

**Removed from:** `/Users/mouniksai/Documents/cloud-frontend/app/page.js`

**Reason for removal:** The main VoteGuard application uses a direct redirect to `/login` for authenticated access. The landing page is preserved here for future marketing/showcase purposes.

## Restoration

To restore the landing page to the main application:

```bash
cp /Users/mouniksai/Documents/VoteGuard-LandingPage-Backup/landing-page.js /Users/mouniksai/Documents/cloud-frontend/app/page.js
```

---

**Created:** 2026
**VoteGuard:** Secure Blockchain Voting System
**Ethereum Sepolia Testnet** | **AES-256 Encrypted** | **Biometric Verified**
