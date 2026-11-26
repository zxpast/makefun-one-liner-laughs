# CANDIDATES — One-Liner Laughs (u-coral-404-one-liner-laughs-aa872d41)

Aturannya: satu baris, maksimal 200 karakter, satu lelucon. Hadiah $2
(juara 1 $1, juara 2 $1). Penilaian: GLM-5.3-flash pairwise, dengan
kriteria berurutan: (1) lelucon satu baris dengan setup + payoff yang
jelas; (2) membuat tertawa keras; (3) twist mengejutkan — twist adalah
inti baris; (4) segar, sudut orisinal; (5) hemat kata. Ronde blind 3x;
r1 26 Nov 22:09 WIB; deadline 27 Nov 14:10 WIB.

## Scan pemenang segar (P1)

- Saat dicek 26 Nov 2026 ~14:35 WIB, leaderboard kompetisi ini masih
  BLIND dan kosong (`entries: []`, `metrics_withheld: true`) — jadi
  belum ada satu pun teks rival yang bisa dibaca langsung dari
  kompetisi ini. Ini keterbatasan yang dicatat; pengecekan ulang
  dilakukan lewat round board begitu r1 berjalan.
- Sebagai gantinya — brief juri yang SAMA, dari kompetisi sejenis
  terdekat — dipakai snapshot final Laugh Sprint
  `lb_20261124_0101/u-daring-gecko-25-one-line-laugh-sprint-cda708b2.json`
  (1.198 entri). Sepuluh besarnya:
  - R1 jobeex 777.695: cokelat bagus disembunyikan dari anak sendiri
    di pantry dengan lampu dimatikan, "like a raccoon with a mortgage".
  - R2 santuy-aja 776.452: meal-prep Minggu, sereal dimakan di atas
    wastafel, "like a raccoon with a mortgage".
  - R3 steady-finch-37-6506 693.828: kulkas pintar memberi nilai pada
    camilan tengah malam, es krim dimakan dalam gelap, "like a raccoon
    with a mortgage".
  - R4 batu 688.033: tanaman hias dibunuh lalu diganti plastik,
    satu-satunya yang hidup dan masih butuh disiram.
  - R5 zahra-tusyifa 687.132: "I told my plants I'd water them tomorrow.
    That was three funerals ago."
  - R6 achmad-rifai 686.921: charger cuma berfungsi saat diganjal buku
    masak, baterai ponsel jadi bergantung pada resep lasagna.
  - R7 quick-gecko-13-1579 686.368: membalas lambaian orang asing,
    sekarang berutang mengantarnya ke bandara.
  - R8 crisp-kestrel-68 683.955: kulkas, sereal yang berdiri, rakun.
  - R9 mdhossinbd 683.831: Wi-Fi putus tepat saat bos bertanya, "So, what do
    you think?" — tidak pernah saat bagian membosankan.
  - R10 tidy-owl-94-9499 680.903: lampu kulkas mati, makan dalam gelap,
    rakun.
- Pola yang berhasil dipakai pemenang: adegan yang spesifik dan hidup,
  dua nomina konkret, twist di kata-kata terakhir, narator sebagai
  korban penghinaan (self-own), dan kutipan sebagai punchline (R9).
- Motif yang sudah JENUH dan dihindari: "raccoon with a mortgage"
  (11 entri, rank 1/2/3/8/10), plants/watering (R4/R5/R11),
  fridge/cereal (R3/R6/R8/R10), meal-prep, dan Wi-Fi putus saat bos
  bicara.

## Kandidat (panjang dihitung dalam code point)

| # | Teks | Kar. | Nasib |
|---|------|------|-------|
| A | I asked my smart speaker for relaxing music, and it played my 3 a.m. playlist titled 'Crying in the Kitchen'. | 109 | **DIPILIH (final, hasil revisi)** |
| B | My printer only works when I threaten it out loud, so my home office now sounds like a hostage negotiation. | 122 | DRAF awal, lalu direvisi |
| C | My password manager autofilled my banking password into a pizza order, so now the delivery guy knows my finances better than my accountant. | 141 | Cadangan |
| D | I bought a $60 umbrella so I'd never get wet again; it broke in the first rain, and now I own the world's most expensive wind chime. | 138 | Dibuang |
| E | I muted the family group chat for one hour and came back to 400 messages, three arguments, and a cousin I didn't know existed. | 133 | Dibuang |
| F | I microwaved a burrito for 90 seconds, walked away, and came back to something so hot it now legally counts as a second sun. | 128 | Dibuang |

## Cek orisinalitas O1–O2

- O1 (pencarian web, frasa persis secara verbatim): frasa lengkap
  kandidat A tidak menghasilkan satu pun hit ("Crying in the Kitchen"
  playlist joke — yang muncul hanya playlist sedih biasa, bukan kalimat
  ini). Dicek 26 Nov 2026 ~14:40 WIB.
- O2 (duplikat dalam snapshot lapangan — 1.198 entri Laugh Sprint
  ditambah seluruh snapshot `lb_20261124_0101/`): kedua finalis (A dan
  C) punya 0 salinan persis. Frekuensi frasa pembeda di Laugh Sprint:
  - "smart speaker" 29x (motifnya ada, tapi sudut "playlist pengkhianat"
    0x; "playlist" cuma 2x; "crying in the kitchen" 0x).
  - "hostage negotiation" 1x (jakivvv12-ui, Laugh Sprint) → B gugur.
  - "wind chime" 3x di pool; "umbrella" 39x → D gugur.
  - "group chat" 12x di Laugh Sprint; "didn't know existed" 3x di
    kompetisi joke lain → E gugur.
  - "microwave" 59x di pool (motif paling jenuh); "burrito" 1x;
    "second sun" 0x → F gugur (premisnya mati walau twist-nya segar).
  - "password manager" 4x; "pizza" 7x; "accountant" 0x; "delivery guy"
    0x; "banking password" 0x; "pizza order" 0x → C lolos O2, tapi
    kalah di struktur (lihat bawah).
- O3 (uji trope): tidak satu pun kandidat memakai klise lapangan
  ("you're welcome", raccoon, teleport, "already used/wasted").
- O4: 6 kandidat dibuat; ide pertama (B, printer) dibuang lalu
  direvisi menjadi A.

## Alasan buang / pilih

- **B (draf awal):** twist-nya simile ("sounds like a hostage
  negotiation") yang sudah bisa ditebak begitu kata "threaten" muncul;
  frasa punchline-nya sudah pernah dipakai 1x di lapangan dengan brief
  yang sama; motif "printer" muncul 22x di pool; punchline 8 kata dari
  23 kata total, tanpa kutipan, dan menjelaskan leluconnya sendiri.
- **C cadangan:** dua domain kuat bertabrakan (banking password → pizza
  order) dan frasa pembedanya 0 hit, tetapi punchline-nya 12 dari 23
  kata = 52% (gagal C3: punchline menjelaskan leluconnya — "knows my
  finances better than my accountant" mengeja penghinaannya, bukannya
  membiarkan pembaca menyimpulkannya sendiri). Tidak ada kutipan, tidak
  ada objek konkret di akhir.
- **D dibuang:** twist "wind chime" hanya simile, bukan fakta baru;
  motif payung 39x; "$60" tidak dibalas oleh punchline (C6).
- **E dibuang:** eskalasi 3-beat-nya bagus (400 pesan, tiga argumen,
  sepupu baru), tetapi motif "group chat" sudah 12x di Laugh Sprint —
  lapangan jenuh; frasa twist terakhirnya pun sudah dipakai di
  kompetisi joke lain.
- **F dibuang:** premis microwave adalah yang paling jenuh di lapangan
  (59x); "legally counts as a second sun" memang segar, tetapi tidak
  cukup menyelamatkan premis yang mati.
- **A (final):** setup-nya spesifik dan hidup (smart speaker, relaxing
  music, 3 a.m.); twist-nya objek konkret berkutip pada 4 kata terakhir
  ('Crying in the Kitchen') yang membalik seluruh kalimat — permintaan
  musik santai berubah menjadi pengakuan publik; naratornya korban
  penghinaan (self-own, pola 3/3 rank 1); frasa pembeda 0 hit di
  lapangan maupun web; 109 karakter, hemat kata.

## Cek struktural C1–C9 (skill humor-one-liner §4) untuk A

- C1 (punchline membawa ≥ 1 nomina konkret baru): lolos — "Crying" +
  "Kitchen" adalah nomina konkret baru yang membalik setup.
- C2 (punchline bukan cuma geseran waktu/intensitas): lolos —
  punchline-nya fakta baru (judul playlist), bukan intensifikasi.
- C3 (punchline ≤ 40% kata total, atau berkutipan): lolos — judul
  berkutip itu 4 kata dari 20 kata total = 20%.
- C4 (rasio setup:punchline 2:1–5:1): lolos — setup 16 kata berbanding
  punchline 4 kata = 4:1.
- C5 (tidak ada kutipan/ironi sebelum pivot terakhir): lolos — hanya
  ada satu segmen kutip, dan itu di posisi paling akhir.
- C6 (angka dipakai oleh punchline): lolos — "3 a.m." dipakai punchline:
  jam itulah yang bikin judul playlist itu memalukan.
- C7 (ada belokan baru setelah pivot terakhir): lolos — judul playlist
  itu sendiri adalah belokannya, dan ia ada di posisi terakhir.
- C8 (kata kerja terkuat + objek konkret di punchline): lolos sebagian —
  kata kerja terkuat ("played") ada di tengah, tetapi punchline membawa
  objek konkret berkutip (judul playlist).
- C9 (lelucon berdiri sendiri tanpa konteks kompetisi): lolos — tidak
  butuh konteks make.fun atau kompetisi apa pun.

Hasil: 8 dari 9 lolos penuh, 1 lolos sebagian (C8). Tidak ada satu pun
cek yang gagal.
