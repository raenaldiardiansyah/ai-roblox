# Brief Sutradara: "Di Kota Ini, Bohong Bikin Membeku"

Video animasi 3D gaya karakter balok untuk TikTok, Reels, dan YouTube Shorts. Dibuat di **Google Antigravity** dengan skill gratis `/roblox3d` dari repo [enraidev/roblox-animation-free-skill](https://github.com/enraidev/roblox-animation-free-skill) (lisensi MIT).

Semua nama set, karakter, ekspresi, gestur, kamera, dan efek suara di brief ini diambil dari `skills/roblox3d/SKILL.md` di repo tersebut, jadi skill bisa memakainya langsung.

Cara pakai untuk yang menerima brief ini:
1. Siapkan komputer (Bagian 1).
2. Salin prompt di Bagian 2 ke chat Antigravity, lalu kirim.
3. Tunggu sampai Antigravity memberi path `out/tiktok_final.mp4`.
4. Cek hasil dengan daftar di Bagian 10. Kalau ada yang kurang, pakai prompt revisi di Bagian 11.

---

## 1. Persiapan komputer (sekali saja)

| Kebutuhan | Versi | Cek |
|---|---|---|
| Node.js | 18 ke atas (disarankan 20+) | `node -v` |
| Python | 3.10 ke atas | `python --version` |
| FFmpeg dan ffprobe | ada di PATH | `ffmpeg -version` |
| Google Chrome atau Microsoft Edge | versi terbaru | untuk render WebGL tanpa layar |
| Paket Python | `numpy faster-whisper edge-tts pillow scipy` | skill memasang sendiri kalau belum ada |
| Internet | saat install dan saat membuat suara | `edge-tts` memakai layanan suara online Microsoft |

**Pasang skill.** Tempel kalimat ini di chat Antigravity:

```text
Tolong install skill GitHub ini ke kamu: https://github.com/enraidev/roblox-animation-free-skill
```

Setelah terpasang, cek kesiapan komputer dengan mengetik `/roblox-animation` di chat (pengecek sistem bawaan skill).

**Catatan keamanan.** Skill ini kode pihak ketiga yang akan menjalankan `npm install`, `pip install`, dan skrip Node/Python di komputer. Baca repo-nya dulu sebelum memasang. Brief ini tidak mengaudit kodenya.

---

## 2. Prompt siap tempel untuk Antigravity

Salin seluruh isi kotak di bawah ini, tempel di chat Antigravity, lalu kirim. Tidak perlu file suara: skill membuat suara narator sendiri dari naskah.

```text
/roblox3d Buat video TikTok 9:16 (1080x1920) dari naskah dan arahan sutradara di bawah. Jalankan sampai selesai tanpa bertanya, lalu berikan path out/tiktok_final.mp4.

=== ATURAN UTAMA ===
- Bahasa: Indonesia.
- Pakai naskah di bawah PERSIS kata per kata sebagai script.txt. Jangan menambah, mengurangi, atau mengganti kalimat. Kata di antara *bintang* adalah kata sorotan caption kuning, dihitung per kata.
- intake_tts.py membuang tanda *. Sesudah intake, tulis ulang script.txt persis seperti naskah di bawah (dengan tanda *) sebelum menulis shots.js.
- Suara narator: id-ID-ArdiNeural (laki-laki). Semua kalimat, termasuk dialog, dibacakan oleh narator yang sama.
- Durasi target 28-38 detik, mengikuti panjang suara.
- Setiap shot 1,5-4,5 detik. Ikat awal tiap shot ke kata pemicu yang disebut di daftar shot (pakai indeks kata dari intake_summary.json atau K.find).
- Gaya: komedi ringan dengan pesan moral, warna cerah, kamera hidup tetapi tidak membuat pusing.
- Jangan memakai logo, nama, atau aset game mana pun. Semua karakter adalah karakter balok buatan sendiri.

=== NASKAH (script.txt) ===
Di kota ini, setiap kali kamu *bohong*, tubuhmu langsung *membeku*.
Raka lupa mengerjakan *PR*.
Bu Guru bertanya, "Raka, mana PR-mu?"
"Ketinggalan di rumah, Bu," jawab Raka.
Saat itu juga, Raka *membeku*.
Satu kelas langsung *terdiam*.
Dinda berbisik, "Bilang saja yang sebenarnya."
"Maaf, Bu. Aku *lupa* mengerjakannya."
Seketika, Raka bisa *bergerak* lagi.
Bu Guru tersenyum. "Terima kasih sudah jujur. Kerjakan sekarang, ya."
Jujur memang berat. Tapi bohong membuatmu *diam* *di* *tempat*.

=== TOKOH ===
1. RAKA (tokoh utama) -> characters/hero.json. Ubah field ini saja:
   hair: messy | face: kid | sleeves: short | extras: ["backpack:#1FA37A"]
   skin: #E8B98A | shirt: #FF7A1A | pants: #2E5BBA | hair_color: #2B1B12
2. DINDA (teman sebangku Raka) -> K.char("dinda", "girl", overrides): baju #E94B8A, celana #3A3A5A, rambut ponytail warna #3B2416.
3. BU GURU -> K.char("guru", "teacher", overrides): baju #2F8F6B.
4. NPC PEMBOHONG di plaza (hanya shot 1-2) -> K.char("npc", "bully").
5. TEMAN SEKELAS -> s.crowd di kursi bawaan classroom (desk0..desk5), murid duduk di kelas. s.crowd memakai nama kursi/spot bawaan set, bukan nama bebas.
6. WARGA KOTA -> s.crowd("warga", ...) berjalan di plaza pada shot 1.

=== SET ===
- Shot 1-2: plaza, light day.
- Shot 3-11: classroom, light indoor. Raka duduk di bangku tengah, Dinda di sebelah kanannya, Bu Guru berdiri di depan kelas. Papan tulis s.board('PR HARI INI') supaya teks bawaan "MATH TEST" tidak muncul.
- Shot 12: schoolyard, light sunset.

=== DAFTAR SHOT ===
Format: kata pemicu | set | kamera | aksi tokoh | ekspresi | SFX.

1. "Di kota ini" | plaza day | wide dari atas, orbit pelan mengelilingi plaza | warga berjalan ramai | happy | sfx wind gain rendah
2. "setiap kali kamu bohong" | plaza day | medium ke NPC | NPC menunjuk ke samping sambil talk, lalu s.freeze NPC tepat di kata "membeku" | sly lalu frozen | sfx freeze di "membeku", sfx gasp dari warga
3. "Raka lupa" | classroom indoor | medium Raka di bangku, push pelan | Raka membuka buku (prop book) dan kertas kosong (prop paper), lalu hands_head | worried | sfx paper
4. "Bu Guru bertanya" | classroom | medium Bu Guru dari depan | Bu Guru point ke arah Raka, talk | neutral | sfx marker kecil
5. "Ketinggalan di rumah" | classroom | close-up Raka | Raka talk, rub_hands, look_around | sly | tanpa SFX
6. "Saat itu juga" | classroom | push cepat ke close-up Raka | s.freeze Raka mulai kata "membeku" sampai kata "mengerjakannya", pose freeze_mid. s.stamp("MEMBEKU!") di kata "membeku" | frozen | sfx freeze lalu sfx boom pelan
7. "Satu kelas" | classroom | wide dari belakang kelas | semua murid menoleh ke Raka (s.look), sebagian shock | shock / surprised | sfx crickets
8. "Dinda berbisik" | classroom | medium dua tokoh dari samping, Dinda di depan | Dinda condong ke Raka, talk pelan | worried | tanpa SFX
9. "Maaf, Bu" | classroom | close-up Raka, lens lebih panjang | Raka masih membeku, wajah menyesal | sad | sfx aww pelan
10. "Seketika" | classroom | medium, orbit setengah putaran | Raka lepas dari freeze, stretch lalu jump kecil | happy lalu laugh | sfx sparkle, lalu sfx rise
11. "Bu Guru tersenyum" | classroom | medium dua tokoh Bu Guru dan Raka | Bu Guru nod, Raka mengangguk lalu write di kertas | smile / happy | sfx ding
12. "Jujur memang berat" | schoolyard sunset | wide, kamera mundur perlahan menjauh | Raka dan Dinda walk berdampingan | smile | sfx kids_laugh gain rendah. s.title("Berani jujur?") di 1,5 detik terakhir

=== QA DAN RENDER ===
- Jalankan preview dulu, lihat contact.jpg dan laporan QA (clip, overlap, framing, blocked, dark). Perbaiki semua shot yang ditandai sebelum render final.
- Pastikan freeze Raka mulai tepat di kata "membeku" (kalimat ke-5) dan lepas di kata "Seketika".
- Render final, mix audio, lalu export_tiktok ke out/tiktok_final.mp4.
- Laporkan path out/tiktok_final.mp4 dan out/final_phone.mp4.
```

---

## 3. Identitas proyek

| Atribut | Isi |
|---|---|
| Judul kerja | Di Kota Ini, Bohong Bikin Membeku |
| Logline | Di kota tempat setiap kebohongan membuat tubuh membeku, Raka harus memilih tetap terkunci atau mengaku lupa mengerjakan PR. |
| Tema dan pesan | Kejujuran. Kalimat penutup: "Jujur memang berat. Tapi bohong membuatmu diam di tempat." |
| Format | Pola "Di kota ini…": satu aturan dunia yang aneh, dilanggar, akibatnya terlihat, lalu dibalik dengan pesan moral |
| Genre dan nada | Komedi ringan dengan sentuhan haru di akhir |
| Penonton | Anak usia 8-15 tahun dan orang tua; aman untuk semua umur |
| Platform | TikTok, Instagram Reels, YouTube Shorts |
| Rasio dan resolusi | 9:16, 1080x1920 |
| Format file | MP4 H.264 yuv420p, audio AAC dengan kenyaringan -14 LUFS (default skill) |
| Durasi | 28-38 detik, mengikuti panjang suara narator |
| Bahasa | Indonesia |
| Gaya visual | Karakter mainan balok 3D, set kota dan sekolah yang cerah |
| Mesin | Skill `/roblox3d`: Three.js dirender di Chrome/Edge tanpa layar |

---

## 4. Tokoh

| Tokoh | Peran | Dasar di skill | Penampilan | Watak |
|---|---|---|---|---|
| Raka | Tokoh utama, murid SD | `characters/hero.json` | Rambut `messy` hitam (#2B1B12), kulit #E8B98A, kaus oranye #FF7A1A lengan pendek, celana biru #2E5BBA, ransel hijau #1FA37A, wajah `kid` | Pelupa, suka mencari alasan, tetapi berhati baik |
| Dinda | Teman sebangku, suara hati Raka | preset `girl` | Rambut `ponytail` cokelat tua (#3B2416), baju merah muda #E94B8A, celana #3A3A5A | Tenang dan jujur |
| Bu Guru | Wali kelas | preset `teacher` | Baju hijau #2F8F6B | Tegas tetapi hangat |
| NPC pembohong | Contoh aturan di awal | preset `bully` | Default preset | Licik, muncul 2 shot saja |
| Teman sekelas | Penonton reaksi | `s.crowd(...)` di kursi `desk0`..`desk5` | Default, sampai 6 orang | Kaget lalu lega |
| Warga kota | Suasana | `s.crowd("warga")` | Default | Ramai, berjalan |

Isi `hero.json` untuk Raka (field lain dibiarkan apa adanya):

```json
{
  "hair": "messy",
  "face": "kid",
  "sleeves": "short",
  "extras": ["backpack:#1FA37A"],
  "skin": "#E8B98A",
  "shirt": "#FF7A1A",
  "pants": "#2E5BBA",
  "hair_color": "#2B1B12"
}
```

Kenapa warnanya begini: oranye Raka kontras dengan hijau Bu Guru dan merah muda Dinda, jadi penonton langsung tahu siapa yang bicara walaupun layar ponselnya kecil.

---

## 5. Lokasi dan properti

| Set skill | Cahaya | Dipakai di shot | Suasana |
|---|---|---|---|
| `plaza` | `day` | 1-2 | Kota ramai, memperkenalkan aturan dunia |
| `classroom` | `indoor` | 3-11 | Konflik utama. Papan tulis bawaan "MATH TEST / 7 x 8 = ?" diganti `s.board('PR HARI INI')` |
| `schoolyard` | `sunset` | 12 | Penutup yang hangat |

Properti dari skill: `book` dan `paper` (PR kosong Raka), `marker` (Bu Guru). Tidak perlu properti lain.

---

## 6. Naskah dan suara

**Naskah final** sama dengan di prompt Bagian 2. Kata di antara `*bintang*` menjadi kata sorotan kuning di caption. Engine menghitung sorotan **per satu kata**, jadi frasa ditulis `*diam* *di* *tempat*`, bukan `*diam di tempat*`. `intake_tts.py` membuang tanda `*` saat membuat suara, jadi `script.txt` harus ditulis ulang dengan tanda `*` sesudah intake.

| Atribut suara | Isi |
|---|---|
| Suara | `id-ID-ArdiNeural` (laki-laki, bawaan skill). Alternatif perempuan: `id-ID-GadisNeural` |
| Pembaca | Satu narator membacakan narasi dan dialog |
| Gaya baca | Seperti mendongeng: tenang, jelas, sedikit lebih lambat dari bicara biasa |
| Jeda | Jeda singkat sesudah "Saat itu juga, Raka membeku." dan sebelum kalimat penutup |
| Kenyaringan | -14 LUFS, diatur otomatis oleh skill |

Kalau ingin suara sendiri (misalnya dari Google AI Studio atau rekaman HP): buat file `.mp3`/`.wav` dari naskah yang sama, unggah ke chat Antigravity, lalu di prompt Bagian 2 ganti baris "Suara narator: id-ID-ArdiNeural…" dengan "Pakai file suara yang saya unggah, dan pakai naskah ini sebagai teks pencocok kata". Skill akan mencocokkan kata per kata dengan faster-whisper.

---

## 7. Daftar shot lengkap

Waktu adalah perkiraan. Patokan sebenarnya adalah kata pemicu, karena skill mengikat shot ke kata di suara.

| # | Perkiraan waktu | Kata pemicu | Set | Kamera | Aksi | Ekspresi | SFX | Teks layar |
|---|---|---|---|---|---|---|---|---|
| 1 | 0,0-2,0 | "Di kota ini" | plaza, day | Wide dari atas, orbit pelan | Warga berjalan | `happy` | `wind` pelan | Caption |
| 2 | 2,0-4,5 | "setiap kali kamu bohong" | plaza, day | Medium ke NPC | NPC menunjuk sambil bicara, lalu membeku di "membeku" | `sly` lalu `frozen` | `freeze`, `gasp` | Sorotan: bohong, membeku |
| 3 | 4,5-6,5 | "Raka lupa" | classroom, indoor | Medium, dorong pelan | Raka membuka buku, kertas kosong, `hands_head` | `worried` | `paper` | Sorotan: PR |
| 4 | 6,5-8,5 | "Bu Guru bertanya" | classroom | Medium dari depan | Bu Guru `point` ke Raka, bicara | `neutral` | `marker` | Caption |
| 5 | 8,5-10,5 | "Ketinggalan di rumah" | classroom | Close-up Raka | Raka bicara, `rub_hands`, `look_around` | `sly` | - | Caption |
| 6 | 10,5-12,5 | "Saat itu juga" | classroom | Dorong cepat ke close-up | Raka membeku, pose `freeze_mid` | `frozen` | `freeze`, `boom` pelan | `s.stamp("MEMBEKU!")` |
| 7 | 12,5-14,5 | "Satu kelas" | classroom | Wide dari belakang kelas | Semua murid menoleh ke Raka | `shock`, `surprised` | `crickets` | Sorotan: terdiam |
| 8 | 14,5-17,0 | "Dinda berbisik" | classroom | Medium dua tokoh dari samping | Dinda condong dan berbisik | `worried` | - | Caption |
| 9 | 17,0-20,0 | "Maaf, Bu" | classroom | Close-up, lensa lebih panjang | Raka masih membeku, menyesal | `sad` | `aww` pelan | Sorotan: lupa |
| 10 | 20,0-22,5 | "Seketika" | classroom | Medium, orbit setengah putaran | Raka lepas, `stretch`, `jump` kecil | `happy` lalu `laugh` | `sparkle`, `rise` | Sorotan: bergerak |
| 11 | 22,5-27,0 | "Bu Guru tersenyum" | classroom | Medium dua tokoh | Bu Guru `nod`, Raka `write` di kertas | `smile`, `happy` | `ding` | Caption |
| 12 | 27,0-33,0 | "Jujur memang berat" | schoolyard, sunset | Wide, kamera mundur perlahan | Raka dan Dinda berjalan berdampingan | `smile` | `kids_laugh` pelan | `s.title("Berani jujur?")` di akhir |

**Arahan kamera umum:**
- Wide untuk memperkenalkan tempat, medium untuk percakapan, close-up untuk emosi dan momen lucu.
- Dorongan kamera cepat hanya sekali, di shot 6 (puncak lucu). Di shot lain kamera bergerak pelan.
- Jaga kepala tokoh di sepertiga atas layar, karena caption ada di bagian bawah.

**Transisi:** potong langsung (cut) di semua shot. Perpindahan set dari plaza ke kelas dan dari kelas ke halaman sekolah juga cut.

---

## 8. Caption dan teks di layar

| Atribut | Isi |
|---|---|
| Caption | Otomatis dari skill, disinkronkan per kata |
| Sorotan | Kata `*bintang*` berwarna kuning: bohong, membeku, PR, membeku, terdiam, lupa, bergerak, diam di tempat |
| Stempel | "MEMBEKU!" di shot 6 lewat `s.stamp` |
| Kartu akhir | "Berani jujur?" lewat `s.title` di 1,5 detik terakhir. Pertanyaan ini memancing komentar |

---

## 9. Suara dan efek

Semua efek memakai SFX bawaan skill (`s.sfx(nama, waktu, gain)`):

| Momen | SFX | Gain |
|---|---|---|
| Plaza ramai | `wind` | rendah |
| NPC dan Raka membeku | `freeze` | normal |
| Warga kaget | `gasp` | normal |
| PR kosong | `paper` | rendah |
| Puncak lucu | `boom` | rendah, sesudah `freeze` |
| Kelas hening | `crickets` | normal |
| Raka menyesal | `aww` | rendah |
| Raka bebas | `sparkle` lalu `rise` | normal |
| Guru memaafkan | `ding` | rendah |
| Penutup | `kids_laugh` | rendah |

Musik latar bisa langsung masuk render: `mix.mjs` mengambil otomatis file pertama di folder `music/` dan menurunkan volumenya di bawah suara narator (default `--music-db -21`). Kalau folder `music/` kosong, video hanya berisi suara narator dan SFX. Pakai musik bebas hak cipta.

---

## 10. Cek kualitas sebelum unggah

- [ ] File `out/tiktok_final.mp4` ada, berukuran 1080x1920, durasi 28-38 detik.
- [ ] Naskah terbaca persis, tidak ada kalimat yang hilang atau berubah.
- [ ] Raka membeku tepat di kata "membeku" (kalimat ke-5) dan bergerak lagi di "Seketika".
- [ ] Laporan QA preview bersih: tidak ada `clip`, `overlap`, `framing`, `blocked`, atau `dark`.
- [ ] Tidak ada wajah atau kepala tokoh yang tertutup caption.
- [ ] Kata sorotan kuning muncul pada kata yang benar, termasuk *diam* *di* *tempat*.
- [ ] Teks bawaan papan tulis "MATH TEST" tidak muncul.
- [ ] Efek suara tidak lebih keras dari suara narator.
- [ ] Tidak ada logo atau nama game di video maupun judul.

---

## 11. Prompt revisi (pakai satu per satu)

Ketik di chat Antigravity yang sama, lalu minta render ulang:

| Kalau masalahnya | Ketik |
|---|---|
| Shot terlalu jauh | "Shot ke-5 kameranya lebih dekat ke wajah Raka, lalu render ulang." |
| Momen beku kurang terasa | "Di shot 6, tambahkan jeda 0,5 detik dan perkeras sfx freeze, lalu render ulang." |
| Warna baju salah | "Ganti baju Raka jadi oranye #FF7A1A sesuai hero.json, lalu render ulang." |
| Tokoh tertutup caption | "Naikkan posisi kamera di shot 8 supaya kepala Dinda tidak tertutup caption." |
| Suara terlalu cepat | "Buat ulang suara narator dengan tempo sedikit lebih lambat, lalu sinkronkan ulang semua shot." |
| Ganti suara perempuan | "Ganti suara narator ke id-ID-GadisNeural, lalu render ulang." |
| Ingin versi lebih pendek | "Hapus kalimat 'Satu kelas langsung terdiam' beserta shot 7, lalu render ulang." |

Beri satu permintaan per pesan, supaya mudah melihat perubahan mana yang berhasil.

---

## 12. Bahan unggah

| Atribut | Isi |
|---|---|
| Judul | Di kota ini, bohong bikin kamu membeku |
| Caption | Raka cuma lupa PR… tapi satu kebohongan bikin dia nggak bisa gerak. Kamu pernah bohong kecil kayak gini? |
| Tagar | #animasi #animasi3d #ceritaanak #kejujuran #ceritapendek #fyp |
| Sampul | Bingkai shot 6 saat stempel "MEMBEKU!" muncul |
| Waktu unggah | Sore atau malam, saat anak dan orang tua aktif |
| Ajakan komentar | Kartu akhir "Berani jujur?" dan pertanyaan di caption |

---

## 13. Risiko dan batasan

- Brief ini disusun dari dokumentasi skill (`README.md` dan `skills/roblox3d/SKILL.md`), belum dicoba render sungguhan. Detail seperti nilai kamera dan posisi tokoh diserahkan ke Antigravity.
- Render pertama lebih lama karena mengunduh model faster-whisper dan paket npm. Lama render bergantung pada kekuatan komputer.
- `edge-tts` butuh internet untuk membuat suara. Kalau offline, pakai file suara sendiri (Bagian 6).
- Efek "membeku" adalah pose diam (`s.freeze`) dengan ekspresi `frozen`. Skill tidak menyebut efek es atau kristal, jadi jangan berharap tubuh Raka berubah menjadi es.
- Karakter dan cerita di brief ini orisinal. Jangan menambahkan logo, nama, atau aset dari game mana pun ke video atau judul.
