# Jelajah Rel Jawa — Explore Java by Train

A lightweight Indonesian train-driving mini game for event booths and phones.
Drive across 12 stations in Java, obey signals and curve limits, and stop
accurately at each platform. Built as one self-contained HTML5 file plus an
Android APK wrapper — no build step, no paid assets, works offline.

**Play:** https://adyshinyo.github.io/jelajah-rel-jawa/ (phone, landscape)
**APK:** `jelajah-rel-jawa.apk` in this repository (or the Download APK button in game)
**Video:** https://youtu.be/kqx-N-pYYbY

## How to play
1. Open the live link, turn the phone horizontal (landscape).
2. Optional: tap **PENGATURAN** (settings) to pick a character profile, train,
   train colour, or upload your own photo as the train skin; set your player name.
3. Tap **MULAI — BERANGKAT**, then drive with the transparent on-screen
   **GAS** (throttle), **REM** (brake), **KLAKSON** (horn), **KAMERA** (camera)
   and **CUACA** (weather) buttons. Slow down near the station and stop at the
   **BERHENTI DI SINI** sign.
4. Tap **LIHAT SKIN KERETA** to orbit your train in POV (front, sides, rear,
   drone), zoom in/out, add rain/fog/dusk/night effects, and download a PNG photo.

## Features
- 12 stations: Gambir, Jatinegara, Bandung, Cirebon, Parujakan, Purwokerto,
  Yogyakarta Tugu, Solo Balapan, Semarang Tawang, Malang, Surabaya Gubeng, Banyuwangi
- City landmarks (Monas, Gedung Sate, Keraton Kasepuhan, Lawang Sewu, Tugu Pahlawan, …)
- 7 distinct trains: KRL commuter, classic diesel, steam Heritage locomotive with
  animated steam, aero diesel, bullet, panorama dome, express
- 4 character profiles with descriptions and bonuses; local multiplayer turns
- Day–dusk–night cycle with weather changing per segment (clear/cloudy/rain/fog,
  rainbow after rain), trackside warung, farmers, children, motorbikes
- v4.2 detailing: spinning spoked bogie wheels, loco numbers & coach lettering,
  gangway bellows, opening doors at stations, platform canopy/yellow safety line/
  benches/station clock/timetable board/kiosk, living passengers (walking with
  suitcases, sitting, on phones, vendor with speech bubble, conductor with flag,
  boarding/alighting), station announcement banner
- Generated rock soundtrack plus train sounds (rail clicks, horn, brakes, crossing bell)
- Photo-upload train skins, POV orbit + zoom, downloadable PNG screenshots

## Run locally
No dependencies. Either open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Tests
```bash
node test.mjs
```
222 checks: characters/stations, embedded avatar integrity, train sounds and
soundtrack scheduling (mock AudioContext), rendering of every train shape from
front/side/rear/drone POVs, steam puffs only on the steam locomotive, landmarks,
skin photo upload, POV zoom, and profile columns.

## Tech / JetBrains workflow
HTML, CSS, JavaScript, Canvas 2D pseudo-3D rendering, Web Audio. The project is
opened and inspected in **JetBrains WebStorm 2026.3.1** (`.idea/`, shared
`.run/` configurations for serving and testing, shared `.editorconfig`).

## Disclosure
Built with AI coding assistance. Character artwork was supplied by the project
owner. Soundtrack and train sounds are generated in code; no copyrighted
recordings or paid assets are used.

## License
MIT — see `LICENSE`.

## v4.3 (18 Des 2026)
- Alur jelas: START → MAIN → AKHIR → SKOR besar → MAIN LAGI reset bersih pemain berikutnya.
- Mode Tantangan Waktu (60 detik, target skor 1.500) & Mode Malam lampu kereta.
- Stasiun baru Tegal (Monumen Bahari) & Kediri (Simpang Lima Gumul) — total 14 stasiun.
- Koleksi stiker stasiun, mini-game ketuk penumpang naik (+50), pengumuman stasiun & selebrasi suara karakter.
