# CHECKS — The Lighthouse Keeper's Last Letter

Diuji Senin 7 Des 2026, ~00:53 WITA, dengan Chromium 131 headless (Playwright)
via `node serve.ts` di `http://localhost:8901`, viewport 1280×720.
Skrip uji: `/tmp/pwtest/test.mjs` (29 checks). **Semua 29 PASS.**

## Playthrough (klik asli di browser)

| # | Check | Hasil |
|---|-------|-------|
| 1 | 4 hotspot ada | PASS |
| 2 | 2 slot inventory ada | PASS |
| 3 | Tanpa overflow horizontal 1280×720 | PASS (scrollW=1280) |
| 4 | Tanpa overflow vertikal 1280×720 | PASS (scrollH=720) |
| 5 | Title card terlihat saat load | PASS |
| 6 | Klik lampu lebih awal ditolak (belum ada kunci/peta) | PASS, dialog memberi petunjuk |
| 7 | Meja memberi Brass Key | PASS |
| 8 | Slot kunci terisi di DOM | PASS |
| 9 | Rak buku memberi Torn Chart | PASS |
| 10 | Slot peta terisi di DOM | PASS |
| 11 | Mira mengarahkan ke lampu setelah kedua benda didapat | PASS |
| 12 | Lampu menyala dengan kedua benda | PASS |
| 13 | Kartu menang muncul | PASS |
| 14 | Beam menyala (scene.lit) | PASS |
| 15 | Statistik menang tampil | PASS |
| 16 | Play Again me-reset state | PASS |
| 17 | Kartu menang hilang setelah reset | PASS |
| 18 | Keyboard 1–4 menyelesaikan game (4 klik) | PASS |

## Screenshot (`?shot=`)

| # | Check | Hasil |
|---|-------|-------|
| 19–22 | `__shotReady` untuk start/play/dialogue/win | PASS semua |
| 23–26 | Ukuran tiap screenshot ≤ 256 KiB | PASS: 87,8 / 82,1 / 81,4 / 84,9 KiB |
| 27 | 0 console error | PASS (sempat 1 error 404 favicon, sudah diperbaiki dengan `<link rel="icon" href="data:,">`) |
| 28 | 0 failed request | PASS |
| 29 | 0 network request eksternal | PASS |

Pemeriksaan statis tambahan: `game/index.html` mengandung **0** referensi `http(s)://`
dan **0** `fetch(` — sepenuhnya self-contained.

## Dossier / main.ts

- `MAKEFUN_OUTPUT_DIR=out node main.ts` → exit 0, `out/dossier.json` terbentuk
  (491.540 byte, cover 0, 4 images), `out/game/index.html` + `out/screenshots/` tersalin.
- `main.ts` identik dengan starter kit (sha256 `a49a31dd…14e`).
- `vendor/makefun-game.ts` tidak diubah (sha256 `dc671875…6129`).
- Kit resmi bounty ini sudah di-download: `kit.tar.gz` (8,9 MB,
  bundle sha256 `a7ec7b11…d1e`), status kompetisi **open** (dicek via API
  `requirements.json`, `entries_close` 2026-12-07T20:00:00Z).

## Yang dicek visual (dibaca langsung dari screenshot)

- 1-start: title card, scene cottage senja, 4 hotspot berdenyut + label "press 1–4",
  dialog Mira, inventory kosong.
- 2-play: kedua slot inventory terisi (Brass Key + Torn Chart), bubble Mira
  "Both! Now light the lamp!", hotspot lampu siap.
- 3-dialogue: kunci terisi, peta kosong, dialog "Nearly there — one more to find."
- 4-win: kartu "The Light Is Back On!", statistik "Solved in 3 clicks and 47 seconds
  · Best: 47s", beam terlihat di jendela, inventory penuh.
