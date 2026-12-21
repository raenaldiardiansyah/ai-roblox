# ai-roblox

Bahan untuk membuat video animasi 3D gaya karakter balok (format "Di kota ini…") dengan **Google Antigravity** dan skill gratis [`/roblox3d`](https://github.com/enraidev/roblox-animation-free-skill). Setiap video punya brief sutradara, prompt siap tempel, dan naskah.

## Isi repo

| File | Isi |
|---|---|
| `video_animasi/prompt-antigravity-live-kickoff.txt` | **Video ringkasan live kick-off Martech Hackathon (sekitar 60 detik).** Tempel isinya ke chat Antigravity |
| `video_animasi/naskah-live-kickoff.txt` | Naskah video kick-off (13 kalimat), untuk membuat suara sendiri |
| `video_animasi/brief-sutradara-live-kickoff.md` | Brief lengkap video kick-off: visi, tokoh, set, 19 shot, cek fakta per kalimat, revisi, bahan unggah |
| `video_animasi/prompt-antigravity.txt` | Video cerita "Di kota ini, bohong bikin membeku" (sekitar 30 detik). Tempel ke Antigravity |
| `video_animasi/naskah.txt` | Naskah video "bohong membeku" |
| `video_animasi/brief-sutradara-roblox3d.md` | Brief lengkap video "bohong membeku", termasuk persiapan komputer dan cara memasang skill |
| `rekap_live/rekap.md` | Rekap live kick-off Martech Hackathon 14 Des 2026, sumber isi video kick-off |
| `rekap_live/transkrip_otomatis.txt` | Transkrip otomatis live kick-off (menit 0:00-59:12, tanpa sesi QnA) |

## Cara pakai

1. Pasang skill di Antigravity: `Tolong install skill GitHub ini ke kamu: https://github.com/enraidev/roblox-animation-free-skill`
2. Siapkan Node.js 18+, Python 3.10+, FFmpeg, dan Chrome atau Edge (rincian di `brief-sutradara-roblox3d.md`, Bagian 1).
3. Salin isi salah satu file `prompt-antigravity*.txt` ke chat Antigravity, lalu kirim.
4. Hasil: `out/tiktok_final.mp4` (1080x1920). Cek dan revisi memakai brief yang sesuai.

## Sumber

**Isi video kick-off**
- Live: [Martech Hackathon, Kick Off Socialization](https://www.youtube.com/live/xGZhu6Qa-Jw), kanal 1ENGAGE, 14 Des 2026
- Rekap dan transkrip di folder `rekap_live/`

**Referensi gaya dan cara membuat**
- [Tutorial Bikin Video Animasi 3D Style Roblox Pakai Claude](https://youtu.be/LLadaRiDKKM), Ridwan Tamami
- [Cara Bikin Animasi Roblox Viral Menggunakan AI - Free Skill](https://youtu.be/CE6nWBVYElQ), Chand Eze
- [How to Create 3D Roblox Animated Videos for TikTok & Shorts Using Google Antigravity](https://youtu.be/cN5cmvm318U), Enrai Dev

**Skill dan dokumentasi teknis**
- [enraidev/roblox-animation-free-skill](https://github.com/enraidev/roblox-animation-free-skill) (MIT): `README.md` dan `skills/roblox3d/SKILL.md` menjadi sumber nama set, tokoh, ekspresi, gerakan, kamera, dan efek suara di semua prompt

## Catatan

- Gambar slide dan rekaman audio live tidak dimasukkan ke repo ini, jadi tautan gambar di `rekap_live/rekap.md` tidak tampil. Rekaman lengkapnya bisa ditonton di link live di atas.
- Transkrip dibuat otomatis dan bisa salah dengar. Angka dan tanggal di rekap memakai slide resmi.
- Prompt belum dicoba render. Skill adalah kode pihak ketiga yang menjalankan `npm install` dan `pip install`, jadi periksa repo-nya sebelum memasang.
- Karakter dan cerita di video adalah buatan sendiri. Jangan memakai logo atau aset resmi game, 1ENGAGE, Meta, atau WhatsApp.
