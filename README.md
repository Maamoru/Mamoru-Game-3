<p align="center">
  <img src="https://raw.githubusercontent.com/Maamoru/Mamoru-FE/main/src/assets/brand/logo-full.png" alt="Mamoru Logo" width="200" />
</p>

<h1 align="center">Mamoru-Game-3 — Color Train Ball-Sensor IoT Firmware (Planned)</h1>

<p align="center">
  Repository firmware IoT yang disiapkan untuk perangkat keras fisik <strong>Gerbong Warna</strong> (Mode <code>MOVE</code>) — mendeteksi bola warna fisik (Merah, Hijau, Biru) dan meneruskannya ke ekosistem <strong>Mamoru</strong> via MQTT.
</p>

<p align="center">
  <a href="https://maamoru.my.id">Live Website</a> ·
  <a href="https://github.com/Maamoru">Organisasi Maamoru</a> ·
  <a href="https://github.com/Maamoru/Mamoru-FE">Frontend</a> ·
  <a href="https://github.com/Maamoru/Mamoru-BE">Backend</a> ·
  <a href="https://github.com/Maamoru/Mamoru-Game-1-2">IoT Game 1 &amp; 2</a>
</p>

---

## Status Pengembangan Saat Ini

> **Status: Tahap Persiapan / Perancangan Perangkat Keras (*Roadmap*)**

Saat ini perangkat fisik yang sudah terintegrasi penuh pada mode **`production`** adalah kontroler 4 tombol **ESP32** ([Mamoru-Game-1-2](https://github.com/Maamoru/Mamoru-Game-1-2)) untuk **Kedai Teaji** dan **Pesta Makan**.

- Pada **`VITE_APP_MODE=demo`** (live di [maamoru.my.id](https://maamoru.my.id)), permainan **Gerbong Warna** sudah dapat dimainkan secara penuh melalui simulasi interaktif di browser.
- Pada **`VITE_APP_MODE=production`**, permainan **Gerbong Warna** sementara menampilkan status *Segera Hadir* hingga modul fisik sensor bola selesai dirakit dan diuji.

---

## Rencana Arsitektur Hardware & Kontrak MQTT

| Komponen / Spesifikasi | Rencana Implementasi |
| --- | --- |
| Mikrokontroler | ESP32 DevKit V1 (WiFi + MQTT) |
| Sensor Input | Sensor warna (`TCS34725` / `TCS3200`) atau 3 jalur sensor IR break-beam untuk bola Merah, Hijau, dan Biru |
| Topik Publish Bola | `mamoru/device/{deviceId}/ball` → `{"color":"RED"\|"GREEN"\|"BLUE","action":"DROP"}` |
| Topik Heartbeat & LWT | `mamoru/device/{deviceId}/status` → `{"deviceId":"mamoru-train-01","online":true}` |
| Integrasi Backend | Diteruskan oleh `Mamoru-BE` melalui SSE (`/api/game/events`) ke `ColorTrainPlayPage` pada `Mamoru-FE` |

---

## Roadmap Berikutnya

1. Perakitan prototipe kotak sortir 3 lubang warna aman untuk anak usia 3–6 tahun.
2. Implementasi firmware PlatformIO (ESP32) untuk pembacaan sensor warna & anti-double-trigger.
3. Penambahan topik `mamoru/device/+/ball` di `Mamoru-BE` dan aktivasi **Gerbong Warna** di `VITE_APP_MODE=production`.
