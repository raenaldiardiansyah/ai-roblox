# Brief Sutradara: "Di Kota Ini, Chat yang Lambat Ditinggal Pelanggan"

Video animasi 3D gaya karakter balok, **durasi sekitar 1 menit**, yang menjelaskan isi live **Kick-off Martech Hackathon 14 Des 2026** (1ENGAGE x Meta). Dibuat di **Google Antigravity** dengan skill `/roblox3d` dari repo [enraidev/roblox-animation-free-skill](https://github.com/enraidev/roblox-animation-free-skill).

- **Sumber isi:** `rekap_live/rekap.md` dan `rekap_live/transkrip_otomatis.txt`. Setiap fakta di naskah dicocokkan ke rekap (lihat Bagian 6).
- **Sumber teknis:** nama set, tokoh, ekspresi, gerakan, kamera, dan efek suara diambil dari `skills/roblox3d/SKILL.md` di repo tersebut.
- **Referensi gaya:** tiga video YouTube yang dikirim user, terutama format "Di kota ini…" dari video Chand Eze dan skill dari video Enrai Dev.

Cara pakai untuk teman yang menerima:
1. Pastikan skill sudah terpasang (lihat Bagian 1 di `brief-sutradara-roblox3d.md`, langkahnya sama).
2. Salin isi `prompt-antigravity-live-kickoff.txt` ke chat Antigravity, lalu kirim.
3. Tunggu sampai Antigravity memberi path `out/tiktok_final.mp4`.
4. Cek dengan daftar di Bagian 9. Revisi dengan prompt di Bagian 10.

---

## 1. Visi sutradara

| Atribut | Keputusan |
|---|---|
| Judul kerja | Di Kota Ini, Chat yang Lambat Ditinggal Pelanggan |
| Logline | Di kota tempat toko yang lambat membalas chat langsung ditinggal pembeli, Raka dan timnya ikut Martech Hackathon untuk membuat agen AI di WhatsApp. |
| Tujuan video | Dalam 1 menit, penonton paham: siapa penyelenggaranya, apa tantangannya, apa yang harus dikirim di fase 1, cara juri menilai, dan alur seleksinya |
| Penonton | Mahasiswa peserta atau calon peserta, teman satu tim, dosen |
| Nada | Cepat, lucu, dan informatif. Seperti trailer, bukan kuliah |
| Struktur | Aturan dunia (masalah) → panggilan (hackathon dibuka) → misi → aturan main fase 1 → tips juri → seleksi → klimaks Hackathon Day → pertanyaan penutup |
| Benang merah | Toko Pak Budi di plaza. Di awal pembelinya pergi karena chat tidak dibalas. Di akhir mereka kembali. Ini menunjukkan manfaat agen AI tanpa harus dijelaskan |
| Platform | TikTok, Reels, YouTube Shorts |
| Rasio dan resolusi | 9:16, 1080x1920 |
| Durasi | 55-65 detik, mengikuti panjang suara narator |
| Format file | MP4 H.264, audio AAC -14 LUFS (default skill) |
| Bahasa | Indonesia |

---

## 2. Naskah (sekitar 140 kata, kira-kira 60 detik)

Kata di antara `*bintang*` menjadi sorotan kuning di caption.

```text
Di kota ini, toko yang lambat membalas *chat* langsung ditinggal pelanggannya.
Karena itu, One Engage dari Sinar Mas dan *Meta* membuka Martech Hackathon.
*422 tim* mahasiswa langsung mendaftar.
Misinya: membuat agen AI di *WhatsApp* dengan Meta Business Agent.
Agen itu menemani pelanggan dari kenal brand, membeli, sampai *kembali lagi*.
Ada enam *brand* nyata untuk dipilih, dari internet rumah sampai investasi.
Fase satu: pilih use case, lalu kirim *proposal* paling lambat 31 Desember.
Belum perlu aplikasi jadi. Juri ingin dokumen yang *jelas*, bukan slide.
Masalah harus *dibuktikan* dengan wawancara, dan jangan serahkan semuanya ke AI.
Nilai terbesar, dua puluh persen, ada di *solusi* dan manfaatnya.
Dari 422 tim, hanya *24* yang lolos. Lalu 12, lalu *6*.
Enam tim terakhir membangun prototipe di *Hackathon Day*, 28 sampai 29 Januari.
Jadi, kalau pelangganmu chat sekarang, siapa yang *menjawab*?
```

"1ENGAGE" sengaja ditulis "One Engage" supaya suara AI tidak membacanya "satu engage".

---

## 3. Pemeran

| Tokoh | Peran | Dasar di skill | Penampilan | Watak |
|---|---|---|---|---|
| Raka | Ketua tim, tokoh utama | `characters/hero.json` | Rambut `short` hitam (#1E1A17), wajah `hero`, kaus biru #2E86FF lengan pendek, celana #263238, kulit #E8B98A, ransel hijau #1FA37A, badge peserta kuning #FFD400 | Semangat, cepat paham |
| Dinda | Anggota tim, penulis proposal | preset `girl` | Rambut `ponytail` cokelat tua #3B2416, baju merah muda #E94B8A | Teliti |
| Bima | Anggota tim, peneliti pengguna | preset `kid` | Topi (`cap`), baju kuning #F5B700 | Suka bertanya |
| Pak Budi | Pemilik toko di plaza | preset `dad` | Celemek (`apron:#8D6E63`), baju #6D4C41 | Sibuk, kewalahan |
| Pak Wali | Pembawa acara kick-off | preset `mayor` | Default preset | Berwibawa |
| Bu Mentor | Pemberi arahan proposal | preset `teacher` | Baju hijau #2F8F6B | Tegas tetapi hangat |
| Juri | Penyeleksi tim | preset `judge` | Default preset, membawa `gavel` | Serius |
| Pembeli | Pelanggan Pak Budi | `s.crowd("pembeli")` | Default, 4-5 orang | Kesal lalu senang |
| Peserta | 422 tim di aula | `s.crowd("peserta")` | Default, sebanyak mungkin | Antusias |

Isi `hero.json` untuk Raka (field lain dibiarkan):

```json
{
  "hair": "short",
  "face": "hero",
  "sleeves": "short",
  "extras": ["backpack:#1FA37A", "badge:#FFD400"],
  "skin": "#E8B98A",
  "shirt": "#2E86FF",
  "pants": "#263238",
  "hair_color": "#1E1A17"
}
```

Warna tim (biru, merah muda, kuning) berbeda tegas supaya ketiganya mudah dibedakan di layar ponsel.

---

## 4. Set dan properti

| Set skill | Cahaya | Shot | Mewakili |
|---|---|---|---|
| `plaza` | `day` | 1-2, 6-7 | Toko Pak Budi dan pembelinya |
| `auditorium` | `indoor` | 3-5 | Live kick-off |
| `classroom` | `indoor` | 8-13 | Mentoring dan penyusunan proposal |
| `townhall` | `day` | 14-16 | Seleksi oleh juri |
| `gym` | `indoor` | 17 | Hackathon Day, tempat membuat prototipe |
| `plaza` | `sunset` | 18-19 | Penutup: pembeli kembali |

Properti dari skill: `micStand` (Pak Wali), `paper` dan `marker` (proposal), `book`, `gavel` (juri), `trophy` (Hackathon Day), `sign` (papan toko Pak Budi).

---

## 5. Daftar shot

Waktu adalah perkiraan. Patokan sebenarnya adalah kata pemicu, karena skill mengikat shot ke kata di suara.

| # | Waktu | Kata pemicu | Set | Kamera | Aksi | Ekspresi | SFX | Teks layar |
|---|---|---|---|---|---|---|---|---|
| 1 | 0-2 | "Di kota ini" | plaza day | Wide dari atas, orbit pelan | Plaza ramai, papan toko (`sign`) di depan Pak Budi | `happy` | `chat` pelan | - |
| 2 | 2-5 | "toko yang lambat" | plaza day | Medium ke Pak Budi | Pak Budi `yawn`; pembeli `walk` menjauh | Pak Budi `sleepy`, pembeli `angry` | `crickets`, `footsteps` | `s.stamp("CHAT TIDAK DIBALAS")` di "ditinggal" |
| 3 | 5-8 | "Karena itu" | auditorium indoor | Medium ke panggung, push pelan | Pak Wali di `micStand`, `wave` lalu `present` | `proud` | `applause` | `s.title("MARTECH HACKATHON")` |
| 4 | 8-10 | "422 tim" | auditorium | Wide dari panggung ke penonton | Peserta `cheer` dan `jump` | `laugh` | `cheer` | `s.stamp("422 TIM")` |
| 5 | 10-13 | "Misinya" | auditorium | Medium tiga tokoh (Raka, Dinda, Bima) | Raka `point_up`, Dinda dan Bima `nod` | `focus` | `ding` | `s.stamp("AGEN AI DI WHATSAPP")` |
| 6 | 13-15 | "Agen itu menemani" | plaza day | Medium, orbit setengah putaran | Raka `present` ke Pak Budi; satu pembeli `walk` mendekat | Pak Budi `surprised` | `whoosh` | - |
| 7 | 15-17 | "kembali lagi" | plaza day | Wide | Pembeli kembali dan `clap`; Pak Budi `celebrate` | `happy` | `cashier` lalu `coin` | - |
| 8 | 17-20 | "Ada enam brand" | classroom indoor | Medium tim di meja | Raka `think`, Dinda `look_around`, Bima `shrug` | `focus` | `pop` | `s.title("6 BRAND NYATA")` |
| 9 | 20-24 | "Fase satu" | classroom | Medium Bu Mentor di depan | Bu Mentor `write` dengan `marker`, lalu `point` ke tim | `neutral` | `marker` | `s.stamp("31 DESEMBER")` di "31 Desember" |
| 10 | 24-26 | "Belum perlu aplikasi jadi" | classroom | Close-up Dinda | Dinda memegang `paper` (`hold`) | `smile` | `paper` | - |
| 11 | 26-28 | "bukan slide" | classroom | Medium Bu Mentor | Bu Mentor `headshake` lalu `nod` ke kertas Dinda | `smug` | `buzzer` pelan di "bukan slide" | - |
| 12 | 28-31 | "Masalah harus dibuktikan" | classroom | Medium dua tokoh | Bima `talk` dengan satu murid, lalu `write` | `focus` | `click` | - |
| 13 | 31-34 | "jangan serahkan semuanya ke AI" | classroom | Close-up Raka lalu Bu Mentor | Raka `rub_hands`; Bu Mentor `cross` lalu `headshake` | Raka `sly`, Bu Mentor `angry` | `bonk` | - |
| 14 | 34-37 | "Nilai terbesar" | townhall day | Medium juri | Juri `hold` gavel, Raka `write` | `focus` | `sparkle` | `s.title("SOLUSI 20%")` |
| 15 | 37-41 | "Dari 422 tim" | townhall | Wide, kamera mundur | Kerumunan peserta, juri `slam` gavel; sebagian peserta `walk` keluar | `shock` | `hammer` di "24" | `s.stamp("24")` |
| 16 | 41-43 | "Lalu 12, lalu 6" | townhall | Push cepat ke tim Raka | Tim Raka tetap berdiri, `hands_head` lalu `celebrate` | `worried` lalu `laugh` | `whoosh` di "12", `boom` di "6" | `s.stamp("12")`, lalu `s.stamp("6")` |
| 17 | 43-49 | "Enam tim terakhir" | gym indoor | Orbit penuh pelan | Tim `ready_clap`, `hold`, `cheer`; `trophy` di meja | `focus` lalu `proud` | `rise`, lalu `confetti` | `s.title("HACKATHON DAY 28-29 JAN")` |
| 18 | 49-54 | "Jadi, kalau pelangganmu" | plaza sunset | Wide, kamera mundur | Pak Budi tersenyum, pembeli ramai kembali | `happy` | `kids_laugh` pelan | - |
| 19 | 54-58 | "siapa yang menjawab" | plaza sunset | Close-up Raka menghadap kamera | Raka `wink` lalu `point` ke kamera | `grin` | `pop` | `s.title("SIAPA YANG MENJAWAB?")` di 1,5 detik terakhir |

**Arahan kamera:**
- Ritme cepat: rata-rata 3 detik per shot. Shot terpanjang hanya shot 17 (klimaks).
- Wide untuk perpindahan tempat, medium untuk penjelasan, close-up untuk punchline (shot 10, 13, 19).
- Push cepat hanya di shot 16, saat jumlah tim mengecil. Shot lain bergerak pelan.
- Kepala tokoh di sepertiga atas layar, karena caption dan stempel angka ada di tengah dan bawah.

**Transisi:** semua potong langsung (cut). Pindah set selalu dimulai dengan shot wide supaya penonton tahu tempatnya berubah.

---

## 6. Cek fakta naskah terhadap rekap

| Kalimat naskah | Sumber di `rekap_live/rekap.md` |
|---|---|
| One Engage dari Sinar Mas dan Meta | Data penting: penyelenggara 1ENGAGE (bagian dari Sinar Mas) bersama Meta (12:08) |
| 422 tim mahasiswa | Data penting: 422 tim (4:49); peserta mahasiswa S1 (13:09) |
| Agen AI di WhatsApp dengan Meta Business Agent | Fokus teknologi Meta Business Agent (15:40); kanal utama WhatsApp (42:51) |
| Dari kenal brand sampai kembali lagi | Slide 1: Customer Engagement Loop, 6 tahap dari awareness sampai re-engagement |
| Enam brand, dari internet rumah sampai investasi | 6 use case: ESTABIZ, MyRepublic, GWS Wellness, Sinar Mas Sekuritas, Sinar Mas Multifinance, SIMinvest |
| Pilih use case, proposal paling lambat 31 Desember | Tanggal penting: batas proposal 31 Des 2026, 23.59 WIB |
| Belum perlu aplikasi jadi | Yang perlu diingat: fase 1 dan 2 belum perlu MVP (19:31, 27:14) |
| Dokumen, bukan slide | Arahan AIBI: bentuknya dokumen, bukan slide presentasi (47:12) |
| Dibuktikan dengan wawancara | Arahan AIBI: validasi dengan wawancara atau user research (56:15) |
| Jangan serahkan semuanya ke AI | Arahan AIBI: jangan bergantung pada AI, juri bisa melihat yang original (56:55) |
| Nilai terbesar 20% di solusi dan manfaatnya | Kriteria penilaian: Solution & Value Proposition 20% |
| 422 → 24 → 12 → 6 | Tahapan seleksi: 422 menjadi 24, lalu 12, lalu 6 tim |
| Hackathon Day 28-29 Januari | Tanggal penting: 28-29 Jan, Jakarta dan BSD |

Penyederhanaan yang disengaja: "dari kenal brand, membeli, sampai kembali lagi" meringkas 6 tahap loop menjadi 3. Hadiah dan jadwal mentorship tidak dimasukkan supaya tetap 1 menit.

---

## 7. Suara narator

| Atribut | Isi |
|---|---|
| Suara | `id-ID-ArdiNeural` (laki-laki, bawaan skill). Alternatif: `id-ID-GadisNeural` |
| Gaya baca | Energik seperti trailer, tempo sedikit lebih cepat dari bicara biasa |
| Jeda | Jeda singkat sesudah kalimat pertama dan sebelum kalimat terakhir |
| Kenyaringan | -14 LUFS, diatur otomatis oleh skill |

Kalau ingin suara sendiri, buat file `.mp3`/`.wav` dari `naskah-live-kickoff.txt`, unggah ke Antigravity, lalu ganti baris "Suara narator…" di prompt dengan "Pakai file suara yang saya unggah, dan pakai naskah ini sebagai teks pencocok kata".

---

## 8. Caption, teks, dan efek suara

- **Caption:** otomatis dari skill, per kata, sorotan kuning pada kata `*bintang*`.
- **Stempel (`s.stamp`):** CHAT TIDAK DIBALAS, 422 TIM, AGEN AI DI WHATSAPP, 31 DESEMBER, 24, 12, 6.
- **Judul (`s.title`):** MARTECH HACKATHON, 6 BRAND NYATA, SOLUSI 20%, HACKATHON DAY 28-29 JAN, SIAPA YANG MENJAWAB?
- **Efek suara:** semuanya bawaan skill (lihat kolom SFX di Bagian 5). Efek tidak boleh lebih keras dari narator.
- **Musik:** `/roblox3d` tidak punya musik latar. Kalau perlu, tambahkan di CapCut sesudah render dengan volume 10-15%.

---

## 9. Cek kualitas sebelum unggah

- [ ] `out/tiktok_final.mp4` ada, 1080x1920, durasi 55-65 detik.
- [ ] Naskah terbaca persis. Angka "422", "24", "12", "6", "31 Desember", dan "28 sampai 29 Januari" diucapkan benar.
- [ ] "One Engage" terdengar benar.
- [ ] Stempel angka muncul tepat saat angkanya diucapkan.
- [ ] Laporan QA preview bersih: tidak ada `clip`, `overlap`, `framing`, `blocked`, atau `dark`.
- [ ] Wajah tokoh tidak tertutup caption atau stempel.
- [ ] Tidak ada logo resmi 1ENGAGE, Meta, WhatsApp, atau game mana pun di video.

---

## 10. Prompt revisi

| Masalah | Ketik di Antigravity |
|---|---|
| Video lebih dari 65 detik | "Percepat suara narator sedikit, lalu sinkronkan ulang semua shot dan render ulang." |
| Angka dibaca salah | "Di naskah, tulis 422 sebagai 'empat ratus dua puluh dua' untuk suara saja, caption tetap angka. Render ulang." |
| Stempel telat | "Majukan s.stamp('24') supaya muncul tepat di kata '24', lalu render ulang." |
| Shot terasa lambat | "Shot 17 dipersingkat jadi 4 detik dan tambah satu shot close-up Raka cheer, lalu render ulang." |
| Pembuka kurang lucu | "Di shot 2, Pak Budi tertidur (sleepy, yawn) dan pembeli pergi dengan headshake. Render ulang." |
| Ganti suara perempuan | "Ganti suara narator ke id-ID-GadisNeural, lalu render ulang." |

Satu permintaan per pesan.

---

## 11. Bahan unggah

| Atribut | Isi |
|---|---|
| Judul | Martech Hackathon dalam 1 menit |
| Caption | 422 tim, 6 brand, 1 misi: agen AI di WhatsApp. Ini ringkasan kick-off Martech Hackathon 1ENGAGE x Meta. Kamu pilih brand yang mana? |
| Tagar | #MartechHackathon #hackathon #mahasiswa #AI #WhatsApp #animasi3d |
| Sampul | Shot 4, saat stempel "422 TIM" muncul |

Sebelum diunggah ke publik, cek dulu aturan panitia soal membagikan materi kick-off.

---

## 12. Risiko dan batasan

- Brief ini belum dicoba render. Posisi tokoh dan nilai kamera diserahkan ke Antigravity.
- Skill menganjurkan naskah 20-45 detik. Naskah ini sekitar 60 detik, jadi render lebih lama dan QA lebih banyak. Kalau gagal, pecah menjadi dua video 30 detik: kalimat 1-6 dan kalimat 7-13.
- `s.stamp` dan `s.title` disebut di skill, tetapi panjang teks maksimalnya tidak dijelaskan. Kalau teks terpotong, pendekkan teksnya.
- Papan toko (`sign`) mungkin tidak bisa diberi tulisan. Tidak masalah, karena ceritanya dibawa narator.
- `edge-tts` butuh internet saat membuat suara.
- Skill ini kode pihak ketiga yang menjalankan `npm install` dan `pip install`. Periksa repo-nya sebelum memasang.
