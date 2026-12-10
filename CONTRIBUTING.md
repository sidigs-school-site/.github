# Panduan Kontribusi

Berlaku untuk semua repo `sidigs-school-site`, kecuali repo tersebut punya `CONTRIBUTING.md` sendiri.

## Sebelum menulis kode

1. Baca `README.md` dan `AGENTS.md` repo yang dikerjakan — aturan di sana wajib.
2. Baca dokumen terkait di [`sidigs-school-site-docs`](https://github.com/sidigs-school-site/sidigs-school-site-docs)
   (multi-tenant, keamanan, API).
3. Cek apakah komponen, service, atau preset yang sudah ada bisa dipakai ulang.

## Aturan utama

- **Isolasi tenant tidak boleh dilanggar.** Setiap query di API dibatasi `tenant_id`; tenant tidak pernah diambil dari body request.
- **Jangan hardcode data sekolah** — nama, logo, warna, domain, menu, kontak selalu dari data.
- **TypeScript strict**, hindari `any`, jangan matikan ESLint/TypeScript.
- **Tipe data bersama** diubah di `sidigs-school-site-contracts`, **preset** di `sidigs-school-site-presets` — bukan disalin ke repo lain.
- **Jangan commit secret** (`.env`, token, kredensial).

## Branch & commit

Branch: `feature/...`, `bugfix/...`, `refactor/...`, `docs/...`

Commit ([Conventional Commits](https://www.conventionalcommits.org/)):
`feat:`, `fix:`, `refactor:`, `docs:`, `style:`, `test:`, `perf:`, `chore:`

```text
feat: add tenant news module
fix: resolve tenant middleware issue
```

## Pull request

Sebelum membuka PR, pastikan di repo yang diubah:

- [ ] Build berhasil
- [ ] Type check lolos
- [ ] Lint lolos
- [ ] Test lolos (dan test baru untuk perilaku baru)
- [ ] Tidak ada kebocoran data antar-tenant
- [ ] Dokumentasi diperbarui bila arsitektur/perilaku berubah

Satu PR = satu perubahan yang utuh. Jelaskan *kenapa*, bukan hanya *apa*.
