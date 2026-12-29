# Factura Simplu

**Dead-simple invoicing for Romanian PFAs, freelancers and micro-companies.**

## The Problem

RO e-Factura is mandatory for most PFAs and companies. You have 5 working days to transmit XML. Many freelancers still use Word/Excel + email, then struggle with ANAF. Existing tools are either expensive, bloated, or too technical. Fines exist. Inactivation risk if you ignore it for 3 months.

Demand for something that "just works" is high. Supply of clean, affordable, Romanian-focused tools is low.

## The Solution

A minimal app that:

- Creates proper invoices (all mandatory fields)
- Generates the XML for e-Factura
- Tracks what was sent
- Reminds you of deadlines
- Works on phone

No full accounting suite. Just invoices. One job, done well.

## Monetization

- Free: 5 invoices / month
- Pro: 49–79 RON/month unlimited + XML export + reminders
- Annual discount

Realistic: 200 paying users at 59 RON = ~12k RON/month. Easy to hit with targeted ads in freelancer groups.

## Action Plan

1. **Validate** (3 days): Post in PFA / freelancer Facebook groups and Reddit. Ask "how do you handle e-Factura?". Offer free beta.
2. **Build** (2 weeks): Core invoice form + PDF + XML generator (use existing RO_CIUS libraries or simple template).
3. **Soft launch**: 20 beta users free for 1 month in exchange for feedback.
4. **Paid**: Add Stripe / PayU. Promote via content (YouTube "cum trimiți e-Factura 2026").

## Tech

Next.js + Supabase + Tailwind. Deploy on Vercel.

## Setup

```bash
npm install
cp .env.example .env.local
npm run dev
```

Simple, clean, reusable. Can be adapted for other countries' e-invoicing later.
