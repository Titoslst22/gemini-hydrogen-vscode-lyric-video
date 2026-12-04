# Dark OLED 3D VS Code Lyric Video Generator

Koleksi **Agent Skills (`SKILL.md`)** untuk membuat video lirik musik vertikal **9:16 (`1080×1920`)** bergaya editor **Dark OLED 3D Macro-Camera VS Code TypeScript**, lengkap dengan *offline zero-lag MP4 exporter* berbasis WebCodecs.

## Katalog Versi

| Versi | Gaya Visual & Tema | Karakteristik Kamera & Efek | Skill File |
| :--- | :--- | :--- | :--- |
| **v1** | Dark OLED Pink / Mood-Adaptive VS Code (`.ts`) | Macro zoom `1.28x–1.36x`, 3D gimbal tilt, *smooth line glide*, pantulan cermin OLED, IntelliSense & diagnostic badges, panel `TERMINAL` | [`v1/SKILL.md`](v1/SKILL.md) |
| **v2** | *(Segera hadir)* | *(Eksperimen gaya kamera & tema v2)* | `v2/SKILL.md` |
| **v3** | *(Segera hadir)* | *(Eksperimen gaya kamera & tema v3)* | `v3/SKILL.md` |

## Struktur Repository

```text
gemini-hydrogen-vscode-lyric-video/
├── README.md
├── examples/
│   └── words.example.json
├── v1/
│   └── SKILL.md
└── v2/
    └── SKILL.md
```

## Cara Penggunaan

1. Buka sesi chat baru di AI (Gemini / agent pendukung `SKILL.md`), lalu aktifkan atau tempel isi dari **`v1/SKILL.md`**.
2. Siapkan dua file berikut saat diminta:
   - **File Audio** (`.mp3`, `.wav`, atau `.m4a`) — *wajib*.
   - **`words.json`** (file timestamp per kata dari Muse atau *forced-aligner* lain) — *opsional, sangat disarankan untuk lagu komersial agar sinkronisasi presisi*.
3. Setelah *interactive canvas player* muncul:
   - Gunakan slider **`Sync Offset (ms)`** jika perlu menggeser timing ketikan terhadap vokal.
   - Klik **`Render MP4 (Zero-Lag)`** untuk mengunduh hasil video `720×1280` atau `1080×1920` (30fps) dengan audio terkunci.

## Contoh Format `words.json`

Lihat contoh lengkapnya di [`examples/words.example.json`](examples/words.example.json):

```json
{
  "words": [
    { "word": "Late", "start": 0.0, "end": 0.45 },
    { "word": "night", "start": 0.45, "end": 0.92 },
    { "word": "screen", "start": 1.0, "end": 1.55 }
  ]
}
```
