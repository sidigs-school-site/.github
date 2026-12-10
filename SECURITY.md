# Kebijakan Keamanan

Platform ini menyimpan data banyak sekolah sekaligus. Kebocoran data antar-tenant kami perlakukan
sebagai insiden keamanan, bukan bug biasa.

## Melaporkan celah

**Jangan buka issue publik.** Laporkan lewat
[GitHub Private Vulnerability Reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability)
di repo yang terdampak (tab **Security → Report a vulnerability**).

Sertakan:

- Repo dan komponen yang terdampak (endpoint, halaman, versi/commit)
- Langkah reproduksi
- Dampak (mis. akses data tenant lain, eskalasi peran, bypass autentikasi)

Kami akan mengonfirmasi laporan, menilai dampaknya, dan mengabari perkembangan perbaikannya.

## Cakupan prioritas

- Akses data atau aksi admin lintas tenant
- Bypass autentikasi / otorisasi (JWT tenant admin maupun Platform Admin)
- Injeksi (SQL, XSS, SSRF) dan upload file berbahaya
- Kebocoran secret, token, atau detail error internal
