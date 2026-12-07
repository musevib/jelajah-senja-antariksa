# Jelajah Senja Antariksa — Misi Enam Planet

Game eksplorasi luar angkasa orisinal untuk bounty make.fun
"Make the best space exploration game" ($175 USDC, 50 tempat dibayar).

Kapten Nara menerbangkan kapal **Senja** ke enam planet dan situs di peta bintang:
Planet Zamrud, Planet Bara, Planet Samudra, Bulan Karang, Planet Kabut, dan
Asteroid Emas. Setiap pendaratan mengumpulkan sumber daya (Kristal, Logam, Air),
mengisi ulang bahan bakar, dan mencatat temuan di **Log Temuan**.

## Cara main

- **WASD / tombol panah** — terbangkan kapal
- **Klik planet** — autopilot terbang ke planet itu (klik ruang kosong = terbang ke titik itu)
- **Mendarat otomatis** saat kapal dekat dengan planet
- **Menang**: kunjungi semua 6 planet. **Kalah**: bahan bakar habis.
- **Enter / klik** di layar judul untuk mulai, **R** untuk main lagi setelah menang/kalah.

## Menjalankan

```sh
node serve.ts
# buka http://localhost:8080
```

Game berupa file statis di `game/` (satu `index.html`, tanpa request jaringan),
`main.ts` (Node 22) menyerahkan game + screenshot ke make.fun, dan
`vendor/makefun-game.ts` adalah salinan kit yang tidak diubah.

Lisensi: MIT.
