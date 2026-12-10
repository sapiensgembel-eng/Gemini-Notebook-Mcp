# Menjalankan Gemini Notebook MCP di OpenBot

Panduan singkat memasang server MCP ini di OpenBot dan memakainya untuk tanya jawab dengan notebook Gemini Notebook (dulu NotebookLM).

## Apa ini

Server MCP yang mengendalikan Chrome asli untuk:

- bertanya ke satu notebook (jawaban datang dari Gemini yang membaca isi notebook),
- menambah sumber (URL atau teks),
- membuat Audio Overview,
- membaca kutipan/sitasi sampai level elemen halaman.

Fork ini menambal deteksi login karena Google mengganti nama NotebookLM menjadi **Gemini Notebook** dan memindahkan halaman ke `notebook.google.com`.

## Prasyarat

- **Node.js** 18 atau lebih baru.
- **Google Chrome** terpasang (Chromium bawaan dipakai sebagai cadangan).
- **OpenBot** sudah jalan di komputer yang sama.
- Satu akun Google yang punya akses ke notebook yang mau dipakai.

## 1. Pasang dan build

```bash
git clone https://github.com/sapiensgembel-eng/Gemini-Notebook-Mcp.git
cd Gemini-Notebook-Mcp
npm install
npm run build
```

`npm run build` menghasilkan `dist/index.js`, file yang nanti dijalankan OpenBot.

## 2. Daftarkan sebagai MCP server di OpenBot

Di OpenBot: **Settings → MCP servers → Tambah server**, lalu isi:

| Kolom | Nilai |
| --- | --- |
| Nama | `notebooklm` |
| Transport | `stdio` |
| Command | `node` |
| Arguments | `/path/ke/Gemini-Notebook-Mcp/dist/index.js` |
| Environment | kosong (opsional, lihat bawah) |
| Working directory | kosong |

Ganti `/path/ke/...` dengan lokasi hasil clone. Setelah disimpan, server muncul sebagai tool `notebooklm.*` untuk semua agen OpenBot.

Kalau lebih suka mengedit berkas konfigurasi, bentuk yang dipakai OpenBot sama dengan konfigurasi MCP standar:

```json
{
  "mcpServers": {
    "notebooklm": {
      "command": "node",
      "args": ["/path/ke/Gemini-Notebook-Mcp/dist/index.js"]
    }
  }
}
```

## 3. Login sekali (wajib)

1. Minta agen memanggil tool `setup_auth`.
2. Jendela Chrome terbuka. Pilih akun Google, masukkan password, setujui sampai halaman Gemini Notebook benar-benar terbuka.
3. Jendela menutup sendiri setelah cookie tersimpan.

Cookie dan profil Chrome disimpan di `~/.local/share/notebooklm-mcp/` (`chrome_profile`, `browser_state`, `library.json`). Setelah langkah ini, server bisa jalan tanpa jendela (headless).

Di server tanpa layar, jalankan login sekali dengan `xvfb-run`:

```bash
xvfb-run -a node dist/index.js
```

## 4. Mulai dipakai

Urutan yang paling sering berguna:

1. `add_notebook` dengan URL share notebook (setelan share: *siapa saja yang punya link*).
2. `ask_question` untuk bertanya. Simpan `session_id` yang dikembalikan dan kirim ulang di pertanyaan berikutnya supaya konteks obrolan nyambung.
3. `add_source` untuk menambah URL atau teks ke notebook; tunggu 5–30 detik sampai terindeks.
4. `get_audio_status` lalu `download_audio` setelah Audio Overview selesai (biasanya 2–10 menit, status `ready`).

## Daftar tool

| Kelompok | Tool |
| --- | --- |
| Tanya jawab | `ask_question` |
| Sumber | `add_source` |
| Perpustakaan | `add_notebook`, `list_notebooks`, `search_notebooks`, `select_notebook`, `get_notebook`, `update_notebook`, `remove_notebook`, `get_library_stats` |
| Audio | `generate_audio`, `get_audio_status`, `download_audio` |
| Sesi | `list_sessions`, `reset_session`, `close_session` |
| Sistem | `setup_auth`, `re_auth`, `get_health`, `cleanup_data` |

## Variabel lingkungan opsional

| Variabel | Guna |
| --- | --- |
| `NOTEBOOKLM_TRANSPORT` | `stdio` (default) atau `http` |
| `HEADLESS` | `true` untuk jalan tanpa jendela setelah login |
| `NOTEBOOK_URL` | Notebook default, jadi tidak perlu pilih tiap kali |
| `BROWSER_CHANNEL` | `chromium` untuk memaksa Chromium bawaan |
| `BROWSER_TIMEOUT` | Batas waktu browser dalam milidetik |
| `ANSWER_TIMEOUT_MS` | Batas waktu menunggu jawaban Gemini |
| `LOGIN_EMAIL` | Email yang dipakai saat `setup_auth` |
| `SESSION_TIMEOUT` | Umur sesi obrolan sebelum kedaluwarsa |

## Batasan yang perlu diingat

- Akun Google gratis: sekitar **50 pertanyaan per hari**.
- Sesi obrolan kedaluwarsa setelah **±15 menit** tanpa aktivitas; pakai `reset_session` untuk memulai topik baru di sesi yang sama.
- Audio Overview adalah satu-satunya keluaran Studio yang tersedia; Video, Mindmap, Flashcard, dan sejenisnya belum diwakili tool.
- Unggah file dan YouTube sebagai sumber belum didukung di v2.0.

## Kalau bermasalah

| Gejala | Penyebab dan solusi |
| --- | --- |
| `setup_auth` bilang gagal padahal sudah login | Versi lama hanya mengenali `notebooklm.google.com`. Fork ini menerima `notebook.google.com` juga; pastikan memakai repo ini. |
| Chrome tidak mau terbuka | Set `BROWSER_CHANNEL=chromium`. |
| Login macet di halaman akun Google | Selesaikan sampai halaman notebook terbuka; jangan tutup jendela lebih awal. |
| Server jalan di VPS tanpa layar | Login sekali via `xvfb-run`, setelah itu aman headless. |
| Jawaban kosong atau timeout | Naikkan `ANSWER_TIMEOUT_MS`, lalu cek `get_health`. |

## Keamanan data

Folder `~/.local/share/notebooklm-mcp/` berisi cookie sesi Google. Jangan di-commit, jangan dibagikan, dan jangan disalin ke repo. Kalau akun dipakai bersama, pakai `re_auth` untuk mengganti akun alih-alih menyalin profil Chrome.

---

Sumber asli: [PleasePrompto/notebooklm-mcp](https://github.com/PleasePrompto/notebooklm-mcp) (MIT).
