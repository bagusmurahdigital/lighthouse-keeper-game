# The Lighthouse Keeper's Last Letter — Misteri Point-and-Click Mini

[![make.fun · best-point-and-click-game-20261206-2000](https://make.fun/badge/best-point-and-click-game-20261206-2000.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![rank](https://make.fun/badge/best-point-and-click-game-20261206-2000/bagusmurahdigital/lighthouse-keeper-game/rank.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![reward](https://make.fun/badge/best-point-and-click-game-20261206-2000/bagusmurahdigital/lighthouse-keeper-game/reward.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)

Entri untuk bounty make.fun **"Make the best point and click game"** — [lihat halaman bounty di make.fun](https://make.fun/bounty/best-point-and-click-game-20261206-2000)
- Slug: `best-point-and-click-game-20261206-2000`
- Halaman bounty: https://make.fun/bounty/best-point-and-click-game-20261206-2000
- Hadiah: $100 USDC di escrow (50 tempat: juara 1 $20, juara 2 $11, juara 3 $7, juara 4 $5, juara 5 $3, juara 6–14 $2, juara 15–50 $1)
- Berakhir: **Selasa 8 Des 2026, 04:00 WITA** (Senin 7 Des 2026, 20:00 UTC)
- File game: `game/index.html` — satu file self-contained. Semua gambar dibuat sendiri dengan SVG/CSS inline, tanpa network, tanpa aset eksternal, tanpa setup. Buka di browser desktop dan langsung main.

## Cerita dan cara main

Senja di cottage penjaga mercusuar. Lampu mercusuar Kakek Elias padam, dan kapal-kapal akan masuk malam ini. Mira, cucu penjaga, butuh bantuanmu.

1. **Klik meja tua** (tombol 1) — laci yang macet menyimpan **Brass Key** (kunci kuningan).
2. **Klik rak buku** (tombol 2) — terselip **Torn Chart** (peta karang yang robek, jalur aman ditandai tinta merah).
3. **Klik Mira** (tombol 3) — dia bercerita dan memberi petunjuk lewat dialog.
4. **Klik mercusuar di jendela** (tombol 4) — kalau sudah pegang kunci + peta, lampu menyala, sinar menyapu karang, dan kamu menang. Kalau belum, Mira mengingatkan apa yang masih kurang.

- Hotspot berdenyut dan berlabel saat di-hover/fokus, jadi jelas bisa diklik.
- Inventory di bawah layar menampilkan 2 benda yang dikumpulkan (ikon SVG + nama).
- Bar dialog menampilkan ucapan Mira di setiap langkah.
- Layar menang menampilkan jumlah klik + waktu + skor terbaik, dan tombol Play Again.
- Suara: bunyi klik kecil dari WebAudio (bisa dimatikan), tanpa file audio.
- Kontrol: mouse/sentuhan, atau keyboard `1`–`4` untuk hotspot, `R` untuk restart. Semua hotspot adalah tombol asli (`<button>`), jadi bisa dipakai dengan Tab + Enter.

## Yang wajib terlihat di screenshot (semua ada)

- Painted scene: cottage di senja hari, jendela menghadap laut + mercusuar, perapian, rak buku, meja, potret Kakek Elias, karpet, dan kucing tidur.
- Karakter: Mira, cucu penjaga mercusuar, berdiri di samping jendela.
- 3 hotspot yang kelihatan bisa dipakai (meja, rak buku, Mira) + hotspot tujuan (mercusuar) yang menyala saat siap.
- 1 dialogue line (bar dialog Mira, selalu terlihat).
- Inventory strip dengan 2 benda (Brass Key + Torn Chart).

## Cara menjalankan

```sh
node serve.ts            # lalu buka http://localhost:8080
# atau: buka langsung game/index.html di browser desktop
# atau: mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # build dossier.json
```

## Screenshot (asli, dari kode game sendiri)

`?shot=start|play|dialogue|win` memainkan aturan asli dari awal dan memotret adegan yang sama persis dengan yang dilihat pemain (`window.__shotReady`).

| File | Adegan |
|------|--------|
| `screenshots/1-start.jpg` (87,8 KiB) | Awal: title card, scene, hotspot menyala, inventory kosong |
| `screenshots/2-play.jpg` (82,1 KiB) | Kedua benda didapat, Mira menyuruh menyalakan lampu |
| `screenshots/3-dialogue.jpg` (81,4 KiB) | Dialog Mira, kunci sudah didapat, peta belum |
| `screenshots/4-win.jpg` (84,9 KiB) | Menang: sinar menyala, kartu kemenangan + statistik |

## Struktur repo (yang akan di-push)

```
main.ts                  # dari starter kit, header diperbarui untuk entri ini; copy game/ + screenshots/ ke out/ + dossier.json
vendor/makefun-game.ts   # dari kit, TIDAK diubah (sha256 dc671875…6129)
game/index.html          # game lengkap, satu file, 29.988 byte
screenshots/1-start.jpg … 4-win.jpg
serve.ts                 # server statis lokal dari kit
shots.json               # definisi 4 adegan screenshot
LICENSE                  # MIT (dari kit)
```

## Catatan orisinalitas

Ide, cerita, nama, dan semua gambar adalah buatan sendiri untuk bounty ini. Bukan jiplakan game komersial apa pun.
