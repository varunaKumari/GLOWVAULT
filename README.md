<div align="center">

# ✨ GlowVault — Science-Backed Skincare

### A premium, luxury skincare e-commerce experience crafted with pure HTML, CSS & JavaScript

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript_ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/)

<br />

[🌐 Live Demo](https://glowvault-henna.vercel.app) · [📝 Report Bug](https://github.com/varunaKumari/GLOWVAULT/issues) · [💡 Request Feature](https://github.com/varunaKumari/GLOWVAULT/issues)

<br />

<img src="https://img.shields.io/badge/Status-Live-brightgreen?style=flat-square" />
<img src="https://img.shields.io/badge/Responsive-Yes-blue?style=flat-square" />
<img src="https://img.shields.io/badge/Frameworks-None-C9A455?style=flat-square" />
<img src="https://img.shields.io/badge/Dependencies-Zero-purple?style=flat-square" />
<img src="https://img.shields.io/badge/Architecture-Single_Page-orange?style=flat-square" />

</div>

---

## 📋 Table of Contents

- [About The Project](#-about-the-project)
- [Preview](#-preview)
- [Features](#-features-at-a-glance)
- [Feature Deep Dive](#-feature-deep-dive)
- [Tech Stack](#-tech-stack)
- [Design System](#-design-system)
- [Product Catalog](#-product-catalog)
- [Project Architecture](#-project-architecture)
- [Getting Started](#-getting-started)
- [Deployment](#-deployment)
- [Performance](#-performance)
- [Browser Support](#-browser-support)
- [Roadmap](#-roadmap)
- [Key Implementation Details](#-key-implementation-details)
- [What I Learned](#-what-i-learned)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)

---

## 🧴 About The Project

**GlowVault** is a premium, fully responsive skincare e-commerce landing page that delivers a luxury brand experience. Every interaction — from the mega navigation dropdowns to the slide-in cart sidebar — has been meticulously crafted to provide a seamless, high-end shopping experience.

> _"Clinically formulated with the finest botanicals and cutting-edge actives. Skincare that works as hard as you do — and shows it."_

### 🎯 What Makes This Special?


---

## 📸 Preview

| Homepage | Product Section |
|:---:|:---:|
| ![Homepage](https://images.unsplash.com/photo-1596462502278-27bfdc403348?w=600&q=80) | ![Products](https://images.unsplash.com/photo-1620916566398-39f1143ab7be?w=600&q=80) |

> 🌐 **[View Live → glowvault-henna.vercel.app](https://glowvault-henna.vercel.app)**

---

## ✨ Features at a Glance

<table>
<tr>
<td width="50%">

### 🎨 Core Features
- 🧭 **Mega Navigation** — Multi-column dropdown menus with visual cards
- 🔍 **Smart Search** — Full-screen overlay with live product filtering
- 🛒 **Cart Sidebar** — Slide-in bag with quantity controls & dynamic totals
- 🔐 **Login Modal** — Authentication form with password toggle
- 📦 **Product Quick View** — Modal with size variants & full details
- 📱 **Fully Responsive** — Pixel-perfect on mobile, tablet & desktop

</td>
<td width="50%">

### 🚀 Bonus Features
- 📌 **Sticky CTA Bar** — Floating action bar appears on scroll
- ✨ **Scroll Animations** — Intersection Observer-based reveal effects
- 📧 **Newsletter Signup** — Email validation with success feedback
- ⌨️ **Keyboard Support** — ESC key closes all overlays & modals
- 🔔 **Announcement Bar** — Top banner with promotional messaging
- 📊 **Social Proof** — Statistics bar & customer testimonials

</td>
</tr>
</table>

---

## ⚡ Feature Deep Dive

### 🧭 Mega Navigation System
| Feature | Details |
|:---|:---|
| **4 Dropdown Categories** | Shop, Explore, Learn, Gifts — each with unique layout |
| **Shop Mega** | 5-column layout with product categories & quick links |
| **Explore Mega** | Visual cards with images for content discovery |
| **Learn Mega** | Educational content links with descriptions |
| **Gifts Mega** | Gift set cards with CTAs and pricing |
| **Interactions** | Smooth CSS transitions, chevron rotation, gold underline |

### 🔍 Smart Search Engine
| Feature | Details |
|:---|:---|
| **Full-Screen Overlay** | Immersive search with backdrop blur (20px) |
| **Live Filtering** | Results update as you type in real-time |
| **Topic Suggestions** | 8 pre-built search chips (Vitamin C, Retinol, etc.) |
| **Visual Results** | Product thumbnails, names, and prices |
| **No Results State** | Helpful suggestion message |
| **Keyboard Support** | ESC to close, auto-focus on open |

### 🛒 Shopping Cart Sidebar
| Feature | Details |
|:---|:---|
| **Slide-in Animation** | Smooth entrance from right with overlay |
| **Quantity Controls** | +/− buttons with live count update |
| **Dynamic Total** | Recalculates on quantity change or removal |
| **Smooth Removal** | Items fade out with translateX animation |
| **Free Shipping** | Status bar showing shipping threshold |
| **Login Prompt** | Quick link to sign in for faster checkout |
| **Trust Signals** | Secure checkout, returns, shipping info |

### 📦 Product Quick View Modal
| Feature | Details |
|:---|:---|
| **Full Details** | Image, name, price, complete description |
| **Size Variants** | 30ml, 50ml, 100ml with toggle selection |
| **Add to Bag** | Directly adds to cart and opens sidebar |
| **Trust Badges** | Free shipping, returns, dermatologist tested |
| **Close Options** | Click outside to close, ESC key support |

### 🔐 User Authentication
| Feature | Details |
|:---|:---|
| **Login Form** | Clean email & password fields with validation |
| **Password Toggle** | Show/hide password with eye icon |
| **Forgot Password** | Password recovery link |
| **Create Account** | Sign-up redirect flow |
| **Newsletter** | Email signup within the login modal |

### ✨ Scroll Animations & UI
| Feature | Details |
|:---|:---|
| **Intersection Observer** | Elements reveal on scroll into viewport |
| **Threshold 0.12** | Triggers when 12% of element is visible |
| **One-Time Trigger** | Elements animate once and stay visible |
| **Sticky CTA Bar** | Floating bar appears after 600px scroll |
| **Announcement Bar** | Promotional banner with link |

---

## 🛠️ Tech Stack

| Technology | Purpose |
|:---|:---|
| **HTML5** | Semantic, accessible markup & page structure |
| **CSS3** | Custom Properties, Grid, Flexbox, Animations, Backdrop Blur |
| **JavaScript ES6+** | DOM manipulation, event handling, state management |
| **Google Fonts** | Cormorant Garamond (display) & DM Sans (body) |
| **Unsplash** | High-quality product photography |
| **Vercel** | Edge network deployment with auto-deploy from GitHub |

---

## 🎨 Design System

### Color Palette

| Color | Hex | Usage |
|:---|:---:|:---|
| 🤍 Warm White | `#FDFAF5` | Primary background |
| 🧈 Cream | `#F5F0E8` | Cards, sections, inputs |
| 🤎 Rich Dark | `#1C1712` | Primary text, dark sections |
| 🟤 Mid Brown | `#4A3F35` | Secondary text, links |
| 🫘 Muted | `#8B7D70` | Captions, labels, placeholders |
| 🪙 Gold | `#C9A455` | Accents, CTAs, active states |
| ✨ Gold Light | `#E8D5A3` | Highlights, announcement bar |
| 🩷 Blush | `#E8C4B0` | Soft accents, hover states |

### Typography

| Font | Weight | Usage |
|:---|:---|:---|
| **Cormorant Garamond** | 300, 400, 600 | Headlines, display text, brand name |
| **DM Sans** | 300, 400, 500 | Body text, UI elements, buttons |

### Design Philosophy

The design mirrors a **premium skincare brand** — think Aesop, Drunk Elephant, The Ordinary:


---

## 🛍️ Product Catalog

| # | Product | Price | Category | Key Ingredients |
|:-:|:---|:---:|:---:|:---|
| 01 | Vitamin C Glow Serum | ₹2,199 | `Serum` | 15% Vitamin C, Ferulic Acid, Hyaluronic Acid |
| 02 | Barrier Restore Moisturiser | ₹1,899 | `Moisturiser` | Ceramides NP/AP/EOP, Niacinamide |
| 03 | Retinol Night Serum | ₹2,599 | `Treatment` | 0.5% Encapsulated Retinol, Bisabolol, Centella |
| 04 | Hyaluronic Plump Serum | ₹1,699 | `Serum` | Triple-weight HA, Peptides, Vitamin B5 |
| 05 | AHA Radiance Exfoliant | ₹1,499 | `Treatment` | 10% Glycolic Acid |
| 06 | Niacinamide Pore Serum | ₹1,399 | `Serum` | 10% Niacinamide, 1% Zinc PCA |
| 07 | Peptide Eye Cream | ₹1,999 | `Eye Care` | Five-Peptide Complex |
| 08 | SPF 50 Day Moisturiser | ₹1,799 | `Moisturiser` | SPF 50 PA++++, Green Tea, Vitamin E |

---

## 📊 Social Proof & Testimonials

### Clinical Results

| Metric | Stat |
|:---|:---:|
| Brighter skin in 14 days | **94%** |
| Improved hydration in 24 hours | **89%** |
| Would recommend to a friend | **97%** |

### Customer Reviews — Overall Rating: ⭐ 4.9/5

| Reviewer | Location | Rating | Highlight |
|:---|:---|:---:|:---|
| Priya S. | Mumbai | ★★★★★ | _"Dark spots I'd had for years have visibly faded"_ |
| Aisha R. | Bengaluru | ★★★★★ | _"My skin texture has never been smoother"_ |
| Neha K. | Delhi | ★★★★★ | _"The only serum that's kept my skin moisturised all day"_ |

---

## 📁 Project Architecture

---

## 📱 Responsive Design

| Screen | Layout | Behavior |
|:---|:---|:---|
| **Desktop (1024px+)** | Full mega nav, multi-column grid | All features, hover interactions |
| **Tablet (768px)** | Adapted grid, touch-friendly | Mega menus, modals optimized |
| **Mobile (<768px)** | Stacked layout, hamburger nav | Full functionality preserved |

---

## 🚀 Getting Started

### Prerequisites

- Any modern web browser (Chrome, Firefox, Edge, Safari)
- Git _(optional, for cloning)_

### Installation

```bash
# Clone the repository
git clone https://github.com/varunaKumari/GLOWVAULT.git

# Navigate to project
cd GLOWVAULT

# Open in browser — that's it! No install, no build, no setup!
start index.html        # Windows
open index.html         # macOS
xdg-open index.html     # Linux
