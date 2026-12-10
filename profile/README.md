<div align="center">

# SIDIGS School Site

**Platform website sekolah multi-tenant — satu codebase, ratusan sekolah, masing-masing dengan identitasnya sendiri.**

![Next.js](https://img.shields.io/badge/Next.js_16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-149ECA?logo=react&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS_11-E0234E?logo=nestjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma_7-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?logo=tailwindcss&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)

</div>

---

## Apa ini?

SIDIGS School Site adalah SaaS website sekolah. Setiap sekolah (tenant) mendapat website publik
sendiri — subdomain atau domain kustom — lengkap dengan CMS admin untuk mengelola profil,
PPDB, berita, agenda, galeri, fasilitas, dan lainnya. Tampilan diambil dari **preset** yang bisa
dipakai ulang, lalu disesuaikan warna dan kontennya per sekolah.

- 🏫 **Multi-tenant** — isolasi data per sekolah ditegakkan di API, bukan hanya di frontend.
- 🎨 **White-label** — logo, warna, navigasi, dan konten 100% dari data; tidak ada sekolah yang di-hardcode.
- 🧩 **Preset** — template situs siap pakai (pesantren, madrasah, PAUD, sekolah bisnis) yang dipilih dari Platform Admin.
- ✍️ **CMS sekolah** — admin sekolah mengelola kontennya sendiri; perubahan tampil tanpa deploy ulang.
- 🔒 **Aman sejak awal** — JWT, validasi di setiap endpoint, rate limit login, upload tervalidasi.

## Arsitektur

```text
Pengunjung ─▶ sidigs-school-site-web (Next.js) ──REST──▶ sidigs-school-site-api (NestJS) ─▶ PostgreSQL
                     │                                        │
                     └──────── @sidigs-school-site/presets ───┤
                     └──────── @sidigs-school-site/contracts ─┘
Calon sekolah ─▶ sidigs-school-site-landing (Next.js) — katalog preset
```

## Repositori

| Repo | Isi |
|---|---|
| [`sidigs-school-site-web`](https://github.com/sidigs-school-site/sidigs-school-site-web) | Frontend Next.js: website tenant, CMS admin sekolah, Platform Admin |
| [`sidigs-school-site-api`](https://github.com/sidigs-school-site/sidigs-school-site-api) | REST API NestJS + Prisma + PostgreSQL — satu-satunya yang menyentuh database |
| [`sidigs-school-site-landing`](https://github.com/sidigs-school-site/sidigs-school-site-landing) | Landing page publik yang menampilkan katalog preset |
| [`sidigs-school-site-presets`](https://github.com/sidigs-school-site/sidigs-school-site-presets) | Paket `@sidigs-school-site/presets` — template situs (`preset.json`) + validator |
| [`sidigs-school-site-contracts`](https://github.com/sidigs-school-site/sidigs-school-site-contracts) | Paket `@sidigs-school-site/contracts` — tipe data bersama (`SchoolData`, envelope API) |
| [`sidigs-school-site-docs`](https://github.com/sidigs-school-site/sidigs-school-site-docs) | Dokumentasi platform: PRD, arsitektur, keamanan, multi-tenant, deployment, spesifikasi |
| [`sidigs-school-site-infra`](https://github.com/sidigs-school-site/sidigs-school-site-infra) | Infrastruktur & deployment (Docker Compose, Caddy) — *dalam persiapan* |

## Preset yang tersedia

| Preset | Kategori |
|---|---|
| Modern Islamic Boarding School | Pesantren |
| Clean Madrasah Modern | Pesantren / Madrasah |
| Corporate Business School | Sekolah internasional & bisnis |
| PAUD Modern Nature | Pendidikan anak usia dini |

## Mulai kontribusi

1. Clone semua repo sebagai folder bersaudara (mis. `sidigs-cms-school/sidigs-school-site-web`, `.../sidigs-school-site-api`, ...) — paket bersama dirujuk lewat `file:../`.
2. Baca `README.md` dan `AGENTS.md` di repo yang dikerjakan, lalu [`sidigs-school-site-docs`](https://github.com/sidigs-school-site/sidigs-school-site-docs).
3. Ikuti [panduan kontribusi](https://github.com/sidigs-school-site/.github/blob/main/CONTRIBUTING.md).

Menemukan celah keamanan? Jangan buka issue publik — lihat [kebijakan keamanan](https://github.com/sidigs-school-site/.github/blob/main/SECURITY.md).

<div align="center">
<sub>Dibangun oleh tim SIDIGS · Simple · Stable · Scalable · Secure · Multi-tenant first</sub>
</div>
