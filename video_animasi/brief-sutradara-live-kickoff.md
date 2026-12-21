# Brief Sutradara: "Di Kota Ini, Chat yang Lambat Ditinggal Pelanggan"

Video animasi 3D gaya karakter balok, **durasi sekitar 1 menit**, yang menjelaskan isi live **Kick-off Martech Hackathon 14 Des 2026** (1ENGAGE x Meta). Dibuat di **Google Antigravity** dengan skill `/roblox3d` dari repo [enraidev/roblox-animation-free-skill](https://github.com/enraidev/roblox-animation-free-skill).

- **Sumber isi:** `rekap_live/rekap.md` dan `rekap_live/transkrip_otomatis.txt`. Setiap fakta di naskah dicocokkan ke rekap (lihat Bagian 6).
- **Sumber teknis:** `skills/roblox3d/SKILL.md`, ditambah kode engine `engines/roblox3d/engine/` (`studio.js`, `sets.js`, `props.js`, `mix.mjs`) dan `scripts/intake_tts.py`. Lihat Bagian 12.
- **Referensi gaya:** tiga video YouTube yang dikirim user, terutama format "Di kota ini…" dari video Chand Eze dan skill dari video Enrai Dev.

Cara pakai untuk teman yang menerima:
1. Pastikan skill sudah terpasang (lihat Bagian 1 di `brief-sutradara-roblox3d.md`, langkahnya sama).
2. Salin isi `prompt-antigravity-live-kickoff.txt` ke chat Antigravity, lalu kirim.
3. Antigravity berhenti di preview QA (`contact.jpg`). Cek dulu, baru minta render final.
4. Cek dengan daftar di Bagian 9. Revisi dengan prompt di Bagian 10.

---

## 1. Visi sutradara

| Atribut | Keputusan |
|---|---|
| Judul kerja | Di Kota Ini, Chat yang Lambat Ditinggal Pelanggan |
| Logline | Di kota tempat toko yang lambat membalas chat langsung ditinggal pembeli, Raka dan timnya ikut Martech Hackathon untuk membuat agen AI di WhatsApp. |
| Tujuan video | Dalam 1 menit, penonton paham: siapa penyelenggaranya, apa tantangannya, apa yang harus dikirim di fase 1, cara juri menilai, dan alur seleksinya |
| Cakupan | Umum, membahas 6 brand sesuai live kick-off. Tidak difokuskan ke satu use case |
| Penonton | Mahasiswa peserta atau calon peserta, teman satu tim, dosen |
| Nada | Cepat, lucu, dan informatif. Seperti trailer, bukan kuliah |
| Struktur | Aturan dunia (masalah) → panggilan (hackathon dibuka) → misi → aturan main fase 1 → tips juri → seleksi → klimaks Hackathon Day → pertanyaan penutup |
| Benang merah | Toko Pak Budi di plaza. Di awal pembelinya pergi karena chat tidak dibalas. Di akhir mereka kembali. Ini menunjukkan manfaat agen AI tanpa harus dijelaskan |
| Platform | TikTok, Reels, YouTube Shorts |
| Rasio dan resolusi | 9:16, 1080x1920 |
| Durasi | 55-60 detik, mengikuti panjang suara narator |
| Format file | MP4 H.264, audio AAC -14 LUFS (default skill) |
| Bahasa | Indonesia |

---

## 2. Naskah (sekitar 140 kata, kira-kira 60 detik)

```text
Di kota ini, toko yang lambat membalas *chat* langsung ditinggal pelanggannya.
Karena itu, One Engage dari Sinar Mas dan *Meta* membuka Martech Hackathon.
*422* *tim* mahasiswa langsung mendaftar.
Misinya: membuat agen AI di *WhatsApp* dengan Meta Business Agent.
Agen itu menemani pelanggan dari kenal brand, membeli, sampai *kembali* *lagi*.
Ada enam *brand* nyata untuk dipilih, dari internet rumah sampai investasi.
Fase satu: pilih use case sampai 16 Desember, lalu kirim *proposal* paling lambat 31 Desember.
Belum perlu aplikasi jadi. Juri ingin dokumen yang *jelas*, bukan slide.
Masalah harus *dibuktikan* dengan wawancara, dan jangan serahkan semuanya ke AI.
Nilai terbesar, dua puluh persen, ada di *solusi* dan manfaatnya.
Dari 422 tim, hanya *24* yang lolos. Lalu 12, lalu *6*.
Enam tim terakhir membangun prototipe di *Hackathon* *Day*, 28 sampai 29 Januari.
Jadi, kalau pelangganmu chat sekarang, siapa yang *menjawab*?
```

Aturan menulis naskah untuk engine ini:
- **Sorotan kuning dihitung per satu kata.** Engine hanya menyalakan token yang diawali dan diakhiri `*`. Frasa ditulis per kata: `*Hackathon* *Day*`, bukan `*Hackathon Day*`.
- **`intake_tts.py` membuang semua tanda `*`** saat membuat suara. Sesudah intake, `script.txt` harus ditulis ulang dengan tanda `*` dari naskah ini supaya sorotan kuning tetap ada.
- "1ENGAGE" sengaja ditulis "One Engage" supaya suara AI tidak membacanya "satu engage".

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
| Pembeli | Pelanggan Pak Budi | `s.crowd(...)` di plaza | Default, 4-5 orang | Kesal lalu senang |
| Peserta | 422 tim | `s.crowd(...)` di auditorium dan townhall | Default, sebanyak kursi yang ada | Antusias |

`s.crowd` di engine membaca nama kursi atau spot bawaan set (`row0`..`row27` di auditorium, `row0`..`row14` di townhall, `desk0`..`desk5` di classroom), bukan nama bebas. Antigravity menyesuaikannya di `shots.js`.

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

## 4. Set, properti, dan teks di set

| Set skill | Cahaya | Shot | Mewakili | Teks di set |
|---|---|---|---|---|
| `plaza` | `day` | 1-2, 6-7 | Toko Pak Budi dan pembelinya | Papan `K.prop('sign', 'TOKO PAK BUDI')` |
| `auditorium` | `indoor` | 3-5 | Live kick-off | Banner panggung bawaan "SPELLING BEE" diganti "MARTECH HACKATHON" |
| `classroom` | `indoor` | 8-13 | Mentoring dan penyusunan proposal | Papan tulis bawaan "MATH TEST / 7 x 8 = ?" diganti `s.board('FASE 1: PROPOSAL\n31 DESEMBER')` |
| `townhall` | `day` | 14-15 | Seleksi oleh juri | Podium bawaan "NO CLAPPING" diganti `s.podium('SELEKSI JURI')` |
| `gym` | `indoor` | 16 | Hackathon Day | Banner bawaan "DODGEBALL CHAMPIONSHIP" diganti "HACKATHON DAY" |
| `plaza` | `sunset` | 17-18 | Penutup: pembeli kembali | Papan "TOKO PAK BUDI" tetap |

Banner auditorium dan gym tidak punya fungsi pengganti, jadi teksnya diubah langsung di salinan `sets.js` di folder proyek video (bukan di repo skill). Papan tulis dan podium cukup memakai `s.board()` dan `s.podium()`.

Properti dari skill: `sign` (papan toko), `micStand` (Pak Wali), `paper` dan `marker` (proposal), `book`, `gavel` (juri), `trophy` (dipegang Raka di shot 16, karena set `gym` tidak punya meja).

---

## 5. Daftar shot

Waktu adalah perkiraan. Patokan sebenarnya adalah kata pemicu, karena skill mengikat shot ke kata di suara. Batas engine: setiap shot minimal 1,5 detik (0,9 detik kalau diberi `{ quick: true }`).

| # | Waktu | Kata pemicu | Set | Kamera | Aksi | Ekspresi | SFX | Teks layar |
|---|---|---|---|---|---|---|---|---|
| 1 | 0-2 | "Di kota ini" | plaza day | Wide dari atas, orbit pelan | Plaza ramai, papan "TOKO PAK BUDI" di depan Pak Budi | `happy` | `chat` pelan | - |
| 2 | 2-5 | "toko yang lambat" | plaza day | Medium ke Pak Budi | Pak Budi `yawn`; pembeli `walk` menjauh | Pak Budi `sleepy`, pembeli `angry` | `crickets`, `footsteps` | `s.stamp("CHAT TIDAK\nDIBALAS")` di "ditinggal" |
| 3 | 5-8 | "Karena itu" | auditorium indoor | Medium ke panggung, push pelan | Pak Wali di `micStand`, `wave` lalu `present` | `proud` | `applause` | `s.title("MARTECH HACKATHON")` |
| 4 | 8-10 | "422 tim" | auditorium | Wide dari panggung ke penonton | Peserta `cheer` dan `jump` | `laugh` | `cheer` | `s.stamp("422 TIM")` |
| 5 | 10-13 | "Misinya" | auditorium | Medium tiga tokoh (Raka, Dinda, Bima) | Raka `point_up`, Dinda dan Bima `nod` | `focus` | `ding` | `s.stamp("AGEN AI\nDI WHATSAPP")` |
| 6 | 13-15 | "Agen itu menemani" | plaza day | Medium, orbit setengah putaran | Raka `present` ke Pak Budi; satu pembeli `walk` mendekat | Pak Budi `surprised` | `whoosh` | - |
| 7 | 15-17 | "kembali lagi" | plaza day | Wide | Pembeli kembali dan `clap`; Pak Budi `celebrate` | `happy` | `cashier` lalu `coin` | - |
| 8 | 17-20 | "Ada enam brand" | classroom indoor | Medium tim di meja | Raka `think`, Dinda `look_around`, Bima `shrug` | `focus` | `pop` | `s.title("6 BRAND NYATA")` |
| 9 | 20-25 | "Fase satu" | classroom | Medium Bu Mentor di depan papan tulis | Bu Mentor `write` dengan `marker`, lalu `point` ke tim | `neutral` | `marker` | Papan tulis "FASE 1: PROPOSAL / 31 DESEMBER"; `s.stamp("31 DESEMBER")` di "31" |
| 10 | 25-27 | "Belum perlu aplikasi jadi" | classroom | Close-up Dinda | Dinda memegang `paper` (`hold`) | `smile` | `paper` | - |
| 11 | 27-29 | "bukan slide" | classroom | Medium Bu Mentor | Bu Mentor `headshake` lalu `nod` ke kertas Dinda | `smug` | `buzzer` pelan di "bukan slide" | - |
| 12 | 29-32 | "Masalah harus dibuktikan" | classroom | Medium dua tokoh | Bima `talk` dengan satu murid, lalu `write` | `focus` | `click` | - |
| 13 | 32-35 | "jangan serahkan semuanya ke AI" | classroom | Close-up Raka lalu Bu Mentor | Raka `rub_hands`; Bu Mentor `cross` lalu `headshake` | Raka `sly`, Bu Mentor `angry` | `bonk` | - |
| 14 | 35-38 | "Nilai terbesar" | townhall day | Medium juri di podium "SELEKSI JURI" | Juri `hold` gavel, Raka `write` | `focus` | `sparkle` | `s.title("SOLUSI 20%")` |
| 15 | 38-44 | "Dari 422 tim" | townhall | Wide, kamera mundur, lalu push cepat ke tim Raka di kata "12" | Juri `slam` gavel; sebagian peserta `walk` keluar; tim Raka tetap berdiri, `hands_head` lalu `celebrate` di "6" | `shock`, lalu `worried`, lalu `laugh` | `hammer` di "24", `whoosh` di "12", `boom` di "6" | `s.stamp("24")`, `s.stamp("12")`, `s.stamp("6")` berurutan |
| 16 | 44-50 | "Enam tim terakhir" | gym indoor | Orbit penuh pelan | Tim `ready_clap`, `cheer`; Raka mengangkat piala dengan gesture `trophy` | `focus` lalu `proud` | `rise`, lalu `confetti` | `s.stamp("HACKATHON DAY\n28-29 JAN")` |
| 17 | 50-55 | "Jadi, kalau pelangganmu" | plaza sunset | Wide, kamera mundur | Pak Budi tersenyum, pembeli ramai kembali | `happy` | `kids_laugh` pelan | - |
| 18 | 55-59 | "siapa yang menjawab" | plaza sunset | Close-up Raka menghadap kamera | Raka `point` ke kamera | `wink` lalu `grin` | `pop` | `s.stamp("SIAPA YANG\nMENJAWAB?")` di 1,5 detik terakhir |

**Arahan kamera:**
- Ritme cepat: rata-rata 3 detik per shot. Shot terpanjang hanya shot 15 (seleksi) dan 16 (klimaks).
- Wide untuk perpindahan tempat, medium untuk penjelasan, close-up untuk punchline (shot 10, 13, 18).
- Push cepat hanya di shot 15, saat jumlah tim mengecil. Shot lain bergerak pelan.
- Kepala tokoh di sepertiga atas layar, karena caption dan stempel ada di tengah dan bawah.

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
| Pilih use case sampai 16 Desember | Tanggal penting: batas memilih use case 16 Des, 23.59 WIB |
| Proposal paling lambat 31 Desember | Tanggal penting: batas proposal 31 Des 2026, 23.59 WIB |
| Belum perlu aplikasi jadi | Yang perlu diingat: fase 1 dan 2 belum perlu MVP (19:31, 27:14) |
| Dokumen, bukan slide | Arahan AIBI: bentuknya dokumen, bukan slide presentasi (47:12) |
| Dibuktikan dengan wawancara | Arahan AIBI: validasi dengan wawancara atau user research (56:15) |
| Jangan serahkan semuanya ke AI | Arahan AIBI: jangan bergantung pada AI, juri bisa melihat yang original (56:55) |
| Nilai terbesar 20% di solusi dan manfaatnya | Kriteria penilaian: Solution & Value Proposition 20% |
| 422 → 24 → 12 → 6 | Tahapan seleksi: 422 menjadi 24, lalu 12, lalu 6 tim |
| Hackathon Day 28-29 Januari | Tanggal penting: 28-29 Jan, Jakarta dan BSD |

Penyederhanaan yang disengaja: "dari kenal brand, membeli, sampai kembali lagi" meringkas 6 tahap loop menjadi 3. Hadiah dan jadwal mentorship tidak dimasukkan supaya tetap 1 menit.

---

## 7. Suara narator dan musik

| Atribut | Isi |
|---|---|
| Suara | `id-ID-ArdiNeural` (laki-laki, Edge TTS bawaan skill). Alternatif: `id-ID-GadisNeural` |
| Tempo | +10% dari normal, supaya terasa seperti trailer dan durasi pas 55-60 detik |
| Jeda | Jeda singkat sesudah kalimat pertama dan sebelum kalimat terakhir |
| Kenyaringan | -14 LUFS, diatur otomatis oleh `mix.mjs` |
| Musik latar | Kosong dulu. `mix.mjs` mengambil otomatis file pertama di folder `music/` dan menurunkan volumenya di bawah suara narator (default `--music-db -21`). Kalau nanti ada musik bebas hak cipta, cukup taruh filenya di `music/`, lalu jalankan mix ulang |

Kalau ingin suara sendiri, buat file `.mp3`/`.wav` dari `naskah-live-kickoff.txt`, unggah ke Antigravity, lalu ganti baris "Suara narator…" di prompt dengan "Pakai file suara yang saya unggah, dan pakai naskah ini sebagai teks pencocok kata".

---

## 8. Caption, teks, dan efek suara

- **Caption:** otomatis dari skill, per kata, sorotan kuning pada kata yang diapit `*`.
- **Stempel (`s.stamp`, sekitar 119 px, bisa beberapa baris dengan `\n`):** CHAT TIDAK / DIBALAS, 422 TIM, AGEN AI / DI WHATSAPP, 31 DESEMBER, 24, 12, 6, HACKATHON DAY / 28-29 JAN, SIAPA YANG / MENJAWAB?
- **Judul (`s.title`, sekitar 76 px, hanya satu baris tanpa pindah baris otomatis):** dipakai untuk teks pendek saja: MARTECH HACKATHON, 6 BRAND NYATA, SOLUSI 20%.
- Kalau teks masih keluar dari sisi layar 9:16, kecilkan lewat opsi `size`.
- **Efek suara:** semuanya bawaan skill (lihat kolom SFX di Bagian 5). Efek tidak boleh lebih keras dari narator.

---

## 9. Cek kualitas

**Tahap preview (`contact.jpg`), sebelum render final:**
- [ ] Laporan QA bersih: tidak ada `clip`, `overlap`, `framing`, `blocked`, atau `dark`.
- [ ] Tidak ada teks bawaan set yang bocor: MATH TEST, NO CLAPPING, SPELLING BEE, DODGEBALL.
- [ ] Semua stempel dan judul utuh di dalam layar.
- [ ] Wajah tokoh tidak tertutup caption atau stempel.

**Tahap final (`out/tiktok_final.mp4`):**
- [ ] Ukuran 1080x1920, durasi 55-60 detik.
- [ ] Naskah terbaca persis. Angka "422", "24", "12", "6", "16 Desember", "31 Desember", dan "28 sampai 29 Januari" diucapkan benar.
- [ ] "One Engage" terdengar benar.
- [ ] Sorotan kuning menyala, termasuk *422* *tim*, *kembali* *lagi*, dan *Hackathon* *Day*.
- [ ] Stempel angka muncul tepat saat angkanya diucapkan.
- [ ] Tidak ada logo resmi 1ENGAGE, Meta, WhatsApp, atau game mana pun di video.

---

## 10. Prompt revisi

| Masalah | Ketik di Antigravity |
|---|---|
| Sorotan kuning hilang | "Tulis ulang script.txt dengan tanda * persis seperti naskah, satu kata per tanda, lalu render ulang." |
| Teks bawaan set masih muncul | "Ganti teks papan tulis, podium, dan banner sesuai Bagian 4 brief, lalu render ulang." |
| Stempel terpotong | "Kecilkan size s.stamp di shot ini dan pecah jadi 2 baris dengan \n, lalu render ulang." |
| Video lebih dari 60 detik | "Naikkan tempo suara narator jadi +15%, lalu sinkronkan ulang semua shot dan render ulang." |
| Angka dibaca salah | "Untuk suara saja, tulis 422 sebagai 'empat ratus dua puluh dua'; caption tetap angka. Render ulang." |
| Stempel telat | "Majukan s.stamp('24') supaya muncul tepat di kata '24', lalu render ulang." |
| Pembuka kurang lucu | "Di shot 2, Pak Budi tertidur (sleepy, yawn) dan pembeli pergi dengan headshake. Render ulang." |
| Tambah musik | "Saya taruh file musik di folder music/. Jalankan mix.mjs ulang dengan auto-ducking." |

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

## 12. Catatan engine (dicek di kode `enraidev/roblox-animation-free-skill`)

| Hal | Bukti di kode | Dampak ke brief |
|---|---|---|
| Sorotan kuning per token | `studio.js`: `hi: /^\*.*\*[^\w]*$/` | Frasa ditulis `*kata* *kata*` |
| `*` dibuang saat membuat suara | `scripts/intake_tts.py`: `script_text.replace("*", "")` | `script.txt` ditulis ulang dengan `*` sesudah intake |
| Teks bawaan set | `sets.js`: MATH TEST, DODGEBALL CHAMPIONSHIP, NO CLAPPING, SPELLING BEE | Diganti lewat `s.board()`, `s.podium()`, dan patch banner |
| Papan toko bisa diberi tulisan | `props.js`: `sign(text, o)` | `K.prop('sign', 'TOKO PAK BUDI')` |
| Musik latar dan auto-ducking | `mix.mjs`: `--music <file> [--music-db -21] [--no-music]`, otomatis membaca folder `music/` | Musik bisa langsung masuk render |
| Batas panjang shot | `studio.js`: `MIN_SHOT = 1.5, MIN_QUICK = 0.9` | Shot "Lalu 12, lalu 6" digabung ke shot 15 |
| Stempel dan judul | `studio.js`: `stamp(text, t, opts)` dan `title(text, t, opts)` dengan opsi `size` | Teks panjang memakai stamp 2 baris |

Temuan ini pertama kali dilaporkan oleh Antigravity milik teman yang menjalankan brief, lalu dicek ulang langsung di kode repo skill.

---

## 13. Risiko dan batasan

- Brief ini belum dicoba render sampai selesai. Posisi tokoh dan nilai kamera diserahkan ke Antigravity.
- Skill menganjurkan naskah 20-45 detik. Naskah ini sekitar 60 detik, jadi render lebih lama dan QA lebih banyak. Kalau gagal, pecah menjadi dua video 30 detik: kalimat 1-6 dan kalimat 7-13.
- Patch banner di `sets.js` hanya berlaku di salinan engine proyek video. Kalau proyek dibuat ulang dari awal, patch perlu diulang.
- `edge-tts` butuh internet saat membuat suara.
- Skill ini kode pihak ketiga yang menjalankan `npm install` dan `pip install`. Periksa repo-nya sebelum memasang.
