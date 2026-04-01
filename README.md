# Logika Financial AI — PWA

Dashboard keuangan AI untuk bisnis menengah Indonesia. Installable sebagai PWA di Android & iOS.

## Stack
- Next.js 14 (App Router)
- TypeScript
- Recharts (visualisasi)
- Groq API — llama-3.3-70b-versatile
- next-pwa (installable PWA)

## Quick Start

```bash
npm install
cp .env.example .env.local
# Edit .env.local → isi GROQ_API_KEY
npm run dev
```

## Deploy ke Vercel

```bash
npm i -g vercel
vercel
# Set environment variable GROQ_API_KEY di Vercel dashboard
```

## Struktur

```
app/
├── layout.tsx          # Root layout + PWA meta
├── globals.css         # Global styles
├── page.tsx            # Main dashboard (semua komponen)
├── lib/
│   └── data.ts         # Seed data demo + helper pct()
└── api/
    └── analyze/
        └── route.ts    # Groq proxy (server-side)
public/
├── manifest.json       # PWA manifest
└── icons/
    ├── icon-192.png    # PWA icon
    └── icon-512.png    # PWA icon (maskable)
```

## Cara Kerja API Key

- **Production**: Set `GROQ_API_KEY` di `.env.local` atau Vercel env vars → key tidak pernah expose ke client
- **Demo/Dev**: User input key di tab ⚙️ Setting → disimpan di localStorage browser user, tidak dikirim ke server kami

## Fitur

- ✅ Dashboard KPI (Pendapatan, Laba, Gross Margin, Burn Rate, Runway)
- ✅ Tren Pendapatan vs Beban (area chart)
- ✅ Laba Bersih per Bulan (bar chart)
- ✅ Deteksi Anomali otomatis
- ✅ Input & edit data bulanan
- ✅ Proyeksi 3 bulan (Base / Optimis +18% / Pesimis −18%)
- ✅ AI Executive Summary (Groq / llama-3.3-70b)
- ✅ Data & API key persisten di localStorage
- ✅ Installable PWA (Android & iOS)

## Next Steps

- [ ] Upload & parse CSV
- [ ] Export PDF laporan
- [ ] Auth (NextAuth / Appwrite)
- [ ] Multi-perusahaan / multi-user
