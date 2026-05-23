# YeahBus — AI-Powered Bus Booking Platform

A complete static HTML / CSS / JS / Bootstrap 5 implementation of the YeahBus platform.

## How to run

Just open `index.html` in any browser — that's it. No build step, no install.

For best results (some browsers block features on `file://`), run a tiny local server:

```bash
# Python 3
cd yeahbus
python -m http.server 8000
# then visit http://localhost:8000
```

## Pages included (v1)

| Page | File | What it shows |
|---|---|---|
| Landing | `index.html` | Hero, search, features, popular routes, AI banner, testimonials, footer |
| Bus search results | `buses.html` | Filters + interactive bus list |
| Seat selection | `seats.html` | Live seat map, boarding/dropping picker, summary |
| Passenger details | `passenger.html` | Form per seat + contact + coupon |
| Payment | `payment.html` | UPI / Card / Wallet / Net Banking tabs |
| Confirmation | `confirmation.html` | Ticket with PNR + QR code |
| Dashboard | `dashboard.html` | Profile, stats, upcoming + past trips |
| Login / Signup | `login.html`, `signup.html` | Split-screen auth |
| About | `about.html` | Story, values, stats |
| Contact | `contact.html` | Form + support channels |
| FAQ | `faq.html` | Bootstrap accordion |
| Terms / Privacy | `terms.html`, `privacy.html` | Legal pages |

Every page has the **AI Travel Companion** floating chat button (bottom-right). Click it and try sending a message.

## Tech

- **HTML5** + **Bootstrap 5.3** (via CDN) + **Bootstrap Icons**
- **Vanilla JavaScript** (no framework)
- **Google Fonts**: Inter + Plus Jakarta Sans
- White + orange premium theme with glassmorphism cards & soft shadows

## File structure

```
yeahbus/
├── index.html            ← landing
├── buses.html, seats.html, passenger.html, payment.html, confirmation.html
├── dashboard.html
├── login.html, signup.html
├── about.html, contact.html, faq.html, terms.html, privacy.html
└── assets/
    ├── css/style.css     ← all custom styles + design tokens
    └── js/
        ├── data.js       ← mock buses, routes, testimonials, FAQs
        └── main.js       ← all interactivity (seat map, AI chat, forms, etc.)
```

## Coming in next iterations

Tell me which to build next — I'll add them on top of this foundation:

- **Admin Dashboard** — users, bookings, revenue charts
- **Operator Dashboard** — manage buses, routes, schedules
- **Live Bus Tracking** map page
- **Offers & Coupons** module
- **Notifications Center**
- **Settings** module
- **Real AI** integration (OpenAI/Gemini) — currently uses canned responses
- **Real backend** (FastAPI / Node.js) with PostgreSQL
- **Payment gateway** integration (Razorpay / Stripe)

Just reply with what you want next!
