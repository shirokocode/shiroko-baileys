

<div align="center">
  <h1>⬡ ShirokoCode</h1>
  <p><em>Library WhatsApp Web API modern berbasis 100% @rexxhayanasi/elaina-baileys — oleh <strong>RyuZen</strong></em></p>

  <!-- Banner video 19:6 (1900x600). Ganti assets/banner.mp4, banner-poster.jpg dan banner.gif untuk memakai banner sendiri. -->
  <video src="https://cdn.zass.in/Aem4qukTB9.mp4" poster="assets/banner-poster.jpg" width="100%" autoplay loop muted playsinline>
    <img src="assets/banner.gif" width="100%" alt="ShirokoCode - banner animasi" />
  </video>
  <br><br>

  <p>
    <a href="https://www.npmjs.com/package/shirokocode">
      <img src="https://img.shields.io/npm/v/shirokocode?color=blueviolet&label=shirokocode&logo=npm" alt="npm version" />
    </a>
    <a href="https://www.npmjs.com/package/shirokocode">
      <img src="https://img.shields.io/npm/dt/shirokocode?color=blueviolet&label=downloads&logo=npm" alt="npm downloads" />
    </a>
    <a href="LICENSE">
      <img src="https://img.shields.io/badge/license-MIT-success" alt="license" />
    </a>
    <img src="https://img.shields.io/badge/Node.js-%3E%3D20-339933?logo=node.js&logoColor=white" alt="Node.js" />
    <img src="https://img.shields.io/badge/Module-ESM-F7DF1E?logo=javascript&logoColor=black" alt="ESM" />
    <img src="https://img.shields.io/badge/MessageBuilder-v4.7-7F5AF0" alt="Message Builder" />
  </p>

  <p>
    <a href="https://whatsapp.com/channel/0029Vb8RvQKEFeXmGnJr621s">
      <img src="https://img.shields.io/badge/Join-WhatsApp%20Channel-25D366?logo=whatsapp&logoColor=white" alt="WhatsApp Channel" />
    </a>
  </p>
</div>

<div align="center">
  <img src="https://user-images.githubusercontent.com/74038190/212257468-1e9a91f1-b636-4676-a213-39d67b2d5d67.gif" width="100%">
</div>

> [!IMPORTANT]
> `shirokocode` adalah library API WhatsApp Web tidak resmi yang ditenagai 100% oleh `@rexxhayanasi/elaina-baileys`. Tidak berafiliasi, tidak diizinkan, tidak dipelihara, tidak disponsori, dan tidak didukung oleh WhatsApp maupun Meta.
>
> Pakai proyek ini dengan bertanggung jawab, dan patuhi Ketentuan Layanan WhatsApp serta hukum yang berlaku.

> [!NOTE]
> Fitur yang direkonstruksi dari bundle WhatsApp Web, beserta sejauh mana masing-masing sudah diverifikasi, didokumentasikan di [EXPERIMENTAL.md](EXPERIMENTAL.md).

> [!NOTE]
> Proyek ini dibangun di atas ekosistem Baileys & ditenagai penuh oleh `@rexxhayanasi/elaina-baileys`, dilengkapi perbaikan, penyesuaian kompatibilitas, dukungan pesan interaktif, dan MessageBuilder bawaan.

> [!CAUTION]
> Channel update proyek yang lama sudah tidak dipakai. Informasi rilis, catatan perubahan, dan pengumuman proyek diterbitkan lewat WhatsApp Channel yang ditautkan di README ini.

---

## 📌 Ringkasan

`shirokocode` adalah library WhatsApp Web API modern berbasis 100% `@rexxhayanasi/elaina-baileys` yang berorientasi ESM untuk pengembangan WhatsApp Multi-Device.

Paket ini menggabungkan lapisan socket, utilitas protokol, dukungan pengalamatan yang sadar LID, dan MessageBuilder bawaan dalam satu dependensi. Button, pesan native-flow, carousel, dan layout AIRich bisa dipakai langsung dari paket ini tanpa memasang dependensi builder terpisah.

### ✨ Yang Menonjol

| Fitur | Keterangan |
|---|---|
| 🔌 Multi-Device | Terhubung ke WhatsApp lewat protokol Baileys Multi-Device. |
| 🔐 Kode Pairing | Mendukung kode pairing biasa maupun kustom 8 karakter. |
| 🖱️ Button Interaktif | Quick reply, URL, copy, call, list/select, lokasi, dan button native-flow lainnya. |
| 🧱 MessageBuilder Terintegrasi | `Button`, `ButtonV2`, `Carousel`, `AIRich`, dan `Toolkit` ada di paket yang sama. |
| 🖼️ Album | Mengirim beberapa gambar/video sebagai satu pesan album. |
| 🔊 Stiker Audio | Stiker yang membawa suara, dari WebP, gambar, atau video, dengan audio Opus/MP4 atau format lain lewat ffmpeg. |
| 🎨 Tema Obrolan Grup | Mengubah tema, warna gelembung, wallpaper bawaan, wallpaper animasi, atau gambar kustom untuk semua anggota grup. |
| 📢 Channel | Membuat, mengikuti, mengubah, bereaksi, dan mengambil data WhatsApp Channel. |
| 👥 Grup | Pembuatan grup, pengelolaan anggota, metadata, pengubahan deskripsi, dan lainnya. |
| 🪪 Pengalamatan LID / PN | Mendukung pengalamatan LID yang baru, sekaligus membuka alternatif PN/JID yang diberikan WhatsApp kalau ada. |
| 📷 Foto Profil | Mengambil, mengubah, dan menghapus foto profil. |
| 🤖 AI Rich | Builder respons rich eksperimental untuk teks, kode, tabel, media, saran, dan layout lainnya. |
| 📞 Panggilan Suara & Video | Melakukan panggilan audio, video, dan berbagi layar di sesi yang sudah dipunyai bot, dengan playlist yang menggerakkan panggilannya. |
| 🗄️ Sesi di Database | Menyimpan sesi di SQLite, PostgreSQL, MySQL, MongoDB, Redis, atau NekoDB, bukan di berkas. |
| 📦 ESM | Paket ESM-first, butuh Node.js 20+; disarankan Node.js 22 atau lebih baru. |

### 🗺️ Apa Saja Yang Bisa Dilakukan?

Baru di sini? Ini seluruh library dalam satu pandangan. Tiap baris menaut ke bagian yang memperlihatkan kodenya.

| Aku mau… | Pakai | Baca |
|---|---|---|
| Login dan tetap login | `useMultiFileAuthState`, `usePostgresAuthState`, … | [Penyimpanan Sesi](#-penyimpanan-sesi) |
| Login tanpa scan QR | kode pairing, termasuk kode kustom 8 karakter | [Kode Pairing](#-kode-pairing), [Kode Pairing Kustom](#kode-pairing-kustom) |
| Menanggapi pesan masuk | `messages.upsert` | [Menerima Pesan](#-menerima-pesan), [Event](#-event) |
| Kirim teks, gambar, video, berkas, lokasi, polling | `sock.sendMessage` | [Mengirim Pesan](#-mengirim-pesan) |
| Kirim button, list, carousel | `Button`, `ButtonV2`, `Carousel` | [MessageBuilder Terintegrasi](#-messagebuilder-terintegrasi) |
| Kirim kartu bergaya AI | `AIRich`, A2UI | [AIRich](#-airich), [Kartu A2UI](#kartu-a2ui) |
| Baca pesan rich yang dikirim bot lain | `readRichMessage` | [Membaca Balik Pesan Rich](#membaca-balik-pesan-rich) |
| Kirim beberapa foto jadi satu postingan | pesan album | [Pesan Album](#-pesan-album) |
| Kirim stiker bersuara | `sock.sendStAudioMessage` | [Stiker Audio](#-stiker-audio-audio-sticker) |
| Mengganti tema atau wallpaper grup | `sock.setThemeGroup` | [Tema Obrolan Grup](#-tema-obrolan-grup-chat-theme) |
| Mengelola channel | helper channel | [Newsletter / Channel](#-newsletter--channel) |
| Mengelola grup | `groupCreate`, `groupParticipantsUpdate`, … | [Pengelolaan Grup](#-pengelolaan-grup) |
| Mengelola komunitas | helper komunitas | [Komunitas](#-komunitas) |
| Blokir, buka blokir, lapor spam | `updateBlockStatus`, `reportSpam` | [Pengaturan Privasi](#-pengaturan-privasi) |
| Tampilkan sedang menulis, tanda dibaca, presence | `sendPresenceUpdate`, `readMessages` | [Presence dan Tanda Dibaca](#-presence-dan-tanda-dibaca) |
| Pin, arsip, bisukan, bintangi chat | `chatModify` | [Keadaan Chat](#-keadaan-chat) |
| Pakai label bisnis dan katalog | helper label dan katalog | [Label](#-label), [Bisnis dan Katalog](#-bisnis-dan-katalog) |
| Buat link panggilan, tolak panggilan | `createCallLink`, `rejectCall` | [Panggilan](#-panggilan) |
| Menelepon orang dan memutar audio | `makeVoipClient`, `voip.call` | [Melakukan Panggilan Suara](#melakukan-panggilan-suara) |
| Memutar antrean lagu di panggilan | `playlist`, `enqueue`, `idle` | [Memainkan Antrean Audio](#memainkan-antrean-audio) |
| Kirim video atau bagikan layar saat panggilan | `video: true`, `screenShare: true` | [Panggilan Video](#panggilan-video), [Berbagi Layar](#berbagi-layar) |
| Menelepon satu grup sekaligus | `voip.callGroup` | [Panggilan Grup](#panggilan-grup) |
| Mengubah atau membaca foto profil | helper foto profil | [Foto Profil](#-foto-profil) |
| Menjadwalkan pesan untuk nanti | pesan terjadwal | [Pesan Terjadwal](#-pesan-terjadwal) |
| Mengikuti perubahan WhatsApp Web | `npm run wa:update` | [Memperbarui Versi WhatsApp Web](#-memperbarui-versi-whatsapp-web) |
| Tahu kalau nomorku sedang bermasalah | sinyal kesehatan akun | [Sinyal Kesehatan Akun](#-sinyal-kesehatan-akun) |
| Paham bedanya jid LID dan PN | helper pengalamatan | [Pengalamatan LID / PN / JID](#-pengalamatan-lid--pn--jid) |
| Tahu kenapa `conversation` kosong | `normalizeMessageContent` | [Semua Jenis Pesan](#-semua-jenis-pesan) |
| Memperbaiki yang rusak | — | [Penanganan Masalah](#-penanganan-masalah) |

---

## 📚 Daftar Isi

- [Ringkasan](#-ringkasan)
  - [Yang Menonjol](#-yang-menonjol)
  - [Apa Saja Yang Bisa Dilakukan?](#-apa-saja-yang-bisa-dilakukan)
- [Kebutuhan](#-kebutuhan)
- [Pemasangan](#-pemasangan)
  - [Paket yang disarankan](#paket-yang-disarankan)
  - [Paket Media Opsional](#paket-media-opsional)
- [Impor](#-impor)
- [Koneksi Dasar](#-koneksi-dasar)
  - [Opsi percobaan ulang dan pairing](#opsi-percobaan-ulang-dan-pairing)
  - [Opsi socket](#opsi-socket)
  - [AnchorGuard (anti-crash / anti-ban)](#anchorguard-anti-crash--anti-ban)
- [Penyimpanan Sesi](#-penyimpanan-sesi)
  - [Multi-berkas (bawaan)](#multi-berkas-bawaan)
  - [Satu berkas](#satu-berkas)
  - [SQLite](#sqlite)
  - [PostgreSQL, MySQL, MongoDB, Redis](#postgresql-mysql-mongodb-redis)
  - [NekoDB](#nekodb)
  - [Menyimpan Kunci Signal di Cache](#menyimpan-kunci-signal-di-cache)
  - [Menyimpan Chat dan Pesan](#menyimpan-chat-dan-pesan)
- [Kode Pairing](#-kode-pairing)
  - [Permintaannya dikonfirmasi server](#permintaannya-dikonfirmasi-server)
  - [Satu kode dalam satu waktu](#satu-kode-dalam-satu-waktu)
  - [Kode Pairing Kustom](#kode-pairing-kustom)
  - [Memeriksa pairing tanpa menyentuh bot yang jalan](#memeriksa-pairing-tanpa-menyentuh-bot-yang-jalan)
- [Menerima Pesan](#-menerima-pesan)
- [Event](#-event)
  - [Koneksi dan kredensial](#koneksi-dan-kredensial)
  - [Pesan](#pesan)
  - [Chat dan kontak](#chat-dan-kontak)
  - [Grup dan komunitas](#grup-dan-komunitas)
  - [Channel](#channel)
  - [Panggilan dan suara](#panggilan-dan-suara)
  - [Lain-lain](#lain-lain)
- [Pengalamatan LID / PN / JID](#-pengalamatan-lid--pn--jid)
- [Mengirim Pesan](#-mengirim-pesan)
  - [Teks](#teks)
  - [Mention (orang & grup)](#mention-orang--grup)
  - [Teruskan dari channel (forwardedNewsletter)](#teruskan-dari-channel-forwardednewsletter)
  - [Gambar](#gambar)
  - [Video](#video)
  - [Dokumen](#dokumen)
  - [Lokasi](#lokasi)
  - [Polling](#polling)
- [External Ad Reply](#-external-ad-reply)
  - [Kenapa kartunya bisa tidak muncul sama sekali](#kenapa-kartunya-bisa-tidak-muncul-sama-sekali)
  - [Click-to-WhatsApp, bentuk yang benar-benar dikirim saat iklan diklik](#click-to-whatsapp-bentuk-yang-benar-benar-dikirim-saat-iklan-diklik)
  - [Kartu dan label "via ad" itu dua hal berbeda](#kartu-dan-label-via-ad-itu-dua-hal-berbeda)
  - [Jangan pernah menyetel `alwaysShowAdAttribution` dari bot](#jangan-pernah-menyetel-alwaysshowadattribution-dari-bot)
- [Kartu Rich Link](#-kartu-rich-link)
  - [Satu impor, seluruh builder](#satu-impor-seluruh-builder)
- [Split Payment dan Pengingat](#-split-payment-dan-pengingat)
- [Gaya Link Preview di Status](#-gaya-link-preview-di-status)
- [Membaca Social Link Preview](#-membaca-social-link-preview)
- [Button](#-button)
  - [Quick Reply + URL + Copy](#quick-reply--url--copy)
  - [Button dengan Gambar](#button-dengan-gambar)
  - [Daftar Helper Button](#daftar-helper-button)
- [Selection / List](#-selection--list)
  - [Dukungan Native Flow](#dukungan-native-flow)
- [ButtonV2](#-buttonv2)
- [Carousel](#-carousel)
- [AIRich](#-airich)
  - [Teks + Kode + Tabel](#teks--kode--tabel)
  - [Kenapa bisa tidak muncul sama sekali](#kenapa-bisa-tidak-muncul-sama-sekali)
  - [Kenapa cuma judulnya yang muncul](#kenapa-cuma-judulnya-yang-muncul)
  - [Apa Yang Bisa Dicampur Dengan Apa](#apa-yang-bisa-dicampur-dengan-apa)
  - [Inline Entity di Dalam Teks](#inline-entity-di-dalam-teks)
  - [Menyunting Pesan Yang Sudah Tampil](#menyunting-pesan-yang-sudah-tampil)
  - [Mencampur Instance](#mencampur-instance)
  - [Membaca Pesan Yang Sudah Ada](#membaca-pesan-yang-sudah-ada)
  - [Primitif Yang Belum Punya Helper](#primitif-yang-belum-punya-helper)
  - [Sisa Katalog Meta AI](#sisa-katalog-meta-ai)
  - [Meneruskan Jawaban Meta AI Yang Asli](#meneruskan-jawaban-meta-ai-yang-asli)
  - [Membaca Balik Pesan Rich](#membaca-balik-pesan-rich)
  - [Kartu A2UI](#kartu-a2ui)
  - [Mini App HTML](#mini-app-html)
  - [Layar Tertanam](#layar-tertanam)
  - [Memeriksa Pesan AI Rich Yang Diterima](#memeriksa-pesan-ai-rich-yang-diterima)
- [Pesan Album](#-pesan-album)
- [Foto + Video Berpasangan (imgvid)](#-foto--video-berpasangan-imgvid)
- [Stiker Audio (Audio Sticker)](#-stiker-audio-audio-sticker)
  - [Masukan](#masukan)
  - [Contoh](#contoh)
  - [Pemasangan yang dibutuhkan](#pemasangan-yang-dibutuhkan)
- [Tema Obrolan Grup (Chat Theme)](#-tema-obrolan-grup-chat-theme)
  - [Bentuk masukan](#bentuk-masukan)
  - [Daftar yang tersedia](#daftar-yang-tersedia)
  - [Wallpaper kustom](#wallpaper-kustom)
  - [Versi klien WhatsApp](#versi-klien-whatsapp)
- [Status](#-status)
  - [Latar, Warna Teks dan Font](#latar-warna-teks-dan-font)
  - [Status Gambar, Video dan Suara](#status-gambar-video-dan-suara)
  - [Stiker Status](#stiker-status)
  - [Status Grup](#status-grup)
  - [Apa Saja Yang Benar-Benar Bisa Digayakan](#apa-saja-yang-benar-benar-bisa-digayakan)
- [Newsletter / Channel](#-newsletter--channel)
  - [Membuat dan Menyunting Channel](#membuat-dan-menyunting-channel)
  - [Mengikuti Channel](#mengikuti-channel)
  - [Membaca Channel](#membaca-channel)
  - [Memposting dan Bereaksi](#memposting-dan-bereaksi)
  - [Status Channel](#status-channel)
  - [Pertanyaan](#pertanyaan)
  - [Admin](#admin)
  - [Mencari Channel](#mencari-channel)
  - [Penindakan](#penindakan)
- [Username & Info](#-username--info)
  - [Username](#username)
  - [Info / Status Teks](#info--status-teks)
  - [Pemberitahuan Ketentuan Layanan](#pemberitahuan-ketentuan-layanan)
  - [Daftar Opt-Out Pemasaran](#daftar-opt-out-pemasaran)
  - [Pengaturan Push](#pengaturan-push)
  - [Link Preview Dari Sisi Server](#link-preview-dari-sisi-server)
- [Pengelolaan Grup](#-pengelolaan-grup)
  - [Membuat Grup](#membuat-grup)
  - [Menambah Anggota](#menambah-anggota)
  - [Mengeluarkan Anggota](#mengeluarkan-anggota)
  - [Promote / Demote](#promote--demote)
  - [Mengubah Deskripsi Grup](#mengubah-deskripsi-grup)
  - [Subjek dan Pengaturan](#subjek-dan-pengaturan)
  - [Siapa Yang Boleh Masuk dan Siapa Yang Boleh Menambah](#siapa-yang-boleh-masuk-dan-siapa-yang-boleh-menambah)
  - [Toggle Riwayat Grup](#toggle-riwayat-grup)
  - [Antrean Permintaan Masuk](#antrean-permintaan-masuk)
  - [Link Undangan](#link-undangan)
  - [Pesan Sementara](#pesan-sementara)
  - [Membaca Grup](#membaca-grup)
- [Komunitas](#-komunitas)
  - [Membuat dan Menautkan](#membuat-dan-menautkan)
  - [Anggota dan Pengaturan](#anggota-dan-pengaturan)
  - [Undangan dan Pembacaan](#undangan-dan-pembacaan)
- [Pengaturan Privasi](#-pengaturan-privasi)
  - [Pesan Sementara Bawaan](#pesan-sementara-bawaan)
  - [Pemblokiran](#pemblokiran)
  - [Melaporkan Spam](#melaporkan-spam)
- [Semua Jenis Pesan](#-semua-jenis-pesan)
  - [Kenapa `conversation` kadang kosong](#kenapa-conversation-kadang-kosong)
  - [84 sisanya](#84-sisanya)
  - [Membaca pesan rich](#membaca-pesan-rich)
- [Presence dan Tanda Dibaca](#-presence-dan-tanda-dibaca)
  - [Menandai Sudah Dibaca](#menandai-sudah-dibaca)
  - [Memeriksa Nomor](#memeriksa-nomor)
- [Keadaan Chat](#-keadaan-chat)
  - [Riwayat dan Sinkronisasi Ulang](#riwayat-dan-sinkronisasi-ulang)
- [Label](#-label)
- [Bisnis dan Katalog](#-bisnis-dan-katalog)
  - [Mengelola Produk](#mengelola-produk)
  - [Profil dan Balasan Cepat](#profil-dan-balasan-cepat)
  - [Mengambil Ulang Media Kedaluwarsa](#mengambil-ulang-media-kedaluwarsa)
  - [Label Anggota Grup](#label-anggota-grup)
- [Panggilan](#-panggilan)
  - [Melakukan Panggilan Suara](#melakukan-panggilan-suara)
  - [Memainkan Antrean Audio](#memainkan-antrean-audio)
  - [Panggilan Video](#panggilan-video)
  - [Berbagi Layar](#berbagi-layar)
  - [Panggilan Grup](#panggilan-grup)
  - [Keluar](#keluar)
- [Foto Profil](#-foto-profil)
  - [Mengambil URL Foto Profil](#mengambil-url-foto-profil)
  - [Mengubah Foto Profil](#mengubah-foto-profil)
  - [Menghapus Foto Profil](#menghapus-foto-profil)
- [Ekspor Yang Berguna](#-ekspor-yang-berguna)
  - [Cache Internal](#cache-internal)
- [Memperbarui Versi WhatsApp Web](#-memperbarui-versi-whatsapp-web)
  - [Versi klien dan fitur yang bergantung padanya](#versi-klien-dan-fitur-yang-bergantung-padanya)
- [Pesan Terjadwal](#-pesan-terjadwal)
- [API Pesan WhatsApp Modern](#-api-pesan-whatsapp-modern)
  - [Message Key](#message-key)
  - [Polling Foto](#polling-foto)
  - [Pesan Pertanyaan](#pesan-pertanyaan)
  - [Jawaban Pertanyaan Masuk](#jawaban-pertanyaan-masuk)
  - [Balasan Pertanyaan](#balasan-pertanyaan)
  - [Jawaban Pertanyaan di Status](#jawaban-pertanyaan-di-status)
  - [Pesan Kutipan Status](#pesan-kutipan-status)
  - [Interaksi Stiker Status](#interaksi-stiker-status)
  - [Notifikasi Status](#notifikasi-status)
  - [Undangan Admin Channel](#undangan-admin-channel)
  - [Undangan Follower Channel V2](#undangan-follower-channel-v2)
  - [Audiens Status Kustom (Teman Dekat)](#audiens-status-kustom-teman-dekat)
  - [Add Yours](#add-yours)
  - [Mention di Status](#mention-di-status)
  - [Reaksi Status Grup](#reaksi-status-grup)
  - [Menambah Opsi Polling](#menambah-opsi-polling)
  - [Pesan Komentar](#pesan-komentar)
  - [Pesan Undangan Acara](#pesan-undangan-acara)
  - [Panggilan Terjadwal](#panggilan-terjadwal)
  - [Penanda Broadcast Lokasi](#penanda-broadcast-lokasi)
  - [Builder Tingkat Rendah](#builder-tingkat-rendah)
- [Sinyal Kesehatan Akun](#-sinyal-kesehatan-akun)
  - [Kuota Pesan ke Chat Baru](#kuota-pesan-ke-chat-baru)
  - [Timelock Reachout](#timelock-reachout)
  - [Memakainya Sebagai Pengaman](#memakainya-sebagai-pengaman)
- [Penanganan Masalah](#-penanganan-masalah)
  - [`Cannot read properties of undefined (reading 'undefined')` saat membalas](#cannot-read-properties-of-undefined-reading-undefined-saat-membalas)
  - [Bot menjawab di semua grup kecuali satu](#bot-menjawab-di-semua-grup-kecuali-satu)
  - [Kode pairing harus tepat 8 karakter](#kode-pairing-harus-tepat-8-karakter)
  - [Kode pairing muncul tapi ponselnya tidak pernah menampilkan prompt](#kode-pairing-muncul-tapi-ponselnya-tidak-pernah-menampilkan-prompt)
  - [Permintaan pairing ditolak dengan 409](#permintaan-pairing-ditolak-dengan-409)
  - [`Socket is required`](#socket-is-required)
  - [Button atau AIRich tergambar berbeda](#button-atau-airich-tergambar-berbeda)
  - [Yang muncul LID, bukan JID nomor telepon](#yang-muncul-lid-bukan-jid-nomor-telepon)
  - [Log `smax-invalid (479)` muncul padahal pesannya sampai](#log-smax-invalid-479-muncul-padahal-pesannya-sampai)
  - [Tema obrolan tidak berubah di HP anggota](#tema-obrolan-tidak-berubah-di-hp-anggota)
  - [Wallpaper kustom memuat terus di HP anggota](#wallpaper-kustom-memuat-terus-di-hp-anggota)
  - [`fluent-ffmpeg is an optional dependency`, atau `image conversion needs sharp`](#fluent-ffmpeg-is-an-optional-dependency-atau-image-conversion-needs-sharp)
  - [Sesi ter-logout](#sesi-ter-logout)
- [Menemukan Bug?](#-menemukan-bug)
- [Kredit](#-kredit)
  - [Pemelihara Proyek](#pemelihara-proyek)
  - [Baileys / Upstream](#baileys--upstream)
  - [Kontribusi Fork / Sumber](#kontribusi-fork--sumber)
  - [MessageBuilder Terintegrasi](#messagebuilder-terintegrasi)
  - [Kontributor Open Source](#kontributor-open-source)
- [TQTO](#-tqto)
- [Lisensi & Kredit](#-lisensi--kredit)

---

## ⚙️ Kebutuhan

- Node.js **20 atau lebih baru** — itu yang dideklarasikan `package.json` dan yang dipaksa oleh pemeriksaan `preinstall`, jadi versi di bawahnya ditolak saat instalasi
- **Disarankan Node.js 22 atau lebih baru**, dan **24** untuk pengembangan serta alur rilis
- npm
- Satu akun WhatsApp untuk pairing

Cek versi Node.js kamu:

```bash
node -v
```

---

## 📦 Pemasangan

Pasang langsung dari npm:

```bash
npm i shirokocode
```

### Paket yang disarankan

Pakai paketnya langsung dengan namanya sendiri:

```json
{
  "type": "module",
  "dependencies": {
    "shirokocode": "latest"
  }
}
```

Paket ini ESM-first. Pakai sintaks `import`, bukan `require()`.

### Paket Media Opsional

Pemasangan dasarnya tidak membawa library pengolah gambar atau video. Ukurannya jadi sekitar 45 MB lebih kecil, dan pilihan build `sharp` diserahkan ke kamu — tidak bentrok dengan versi yang sudah dipaku proyekmu.

```bash
npm i sharp            # thumbnail, resize, MessageBuilder Toolkit.resize
npm i fluent-ffmpeg    # frame preview video, MessageBuilder Toolkit.getMp4Preview
```

Penanganan media memakai library gambar mana pun yang ditemukan, dengan urutan ini:

| Paket | Dipakai untuk |
|---|---|
| `sharp` | pilihan utama, paling cepat |
| `@napi-rs/image` | cadangan |
| `jimp` | cadangan murni JS, tanpa build native |

Mengirim teks biasa, button, polling, channel, dan pesan AI Rich tidak butuh satu pun dari itu. Mengirim media tanpa ketiganya melempar `No image processing library available`; memanggil `Toolkit.resize` atau `Toolkit.getMp4Preview` tanpa paketnya melempar pesan yang menyebutkan apa yang harus dipasang.

Periksa saat runtime sebelum mengandalkan salah satunya:

```js
import { hasOptionalMedia } from 'shirokocode'

await hasOptionalMedia('sharp')          // false kalau belum terpasang
await hasOptionalMedia('fluent-ffmpeg')
```

---

## 📥 Impor

```js
import makeWASocket from 'shirokocode'
```

Mengimpor utilitas tambahan:

```js
import makeWASocket, {
  useMultiFileAuthState,
  DisconnectReason,
  Button,
  ButtonV2,
  Carousel,
  AIRich,
  Toolkit,
  MessageBuilder,
  MB
} from 'shirokocode'
```

> [!NOTE]
> MessageBuilder sudah terintegrasi. Kamu tidak perlu memasang `baileys-mbuilder` secara terpisah.

---

## 🚀 Koneksi Dasar

```js
import makeWASocket, {
  useMultiFileAuthState,
  DisconnectReason
} from 'shirokocode'
import pino from 'pino'

async function startSock() {
  const { state, saveCreds } = await useMultiFileAuthState('./session')

  const sock = makeWASocket({
    auth: state,
    logger: pino({ level: 'silent' })
  })

  sock.ev.on('creds.update', saveCreds)

  sock.ev.on('connection.update', ({ connection, lastDisconnect }) => {
    if (connection === 'open') {
      console.log('WhatsApp tersambung')
    }

    if (connection === 'close') {
      const statusCode = lastDisconnect?.error?.output?.statusCode
      const shouldReconnect = statusCode !== DisconnectReason.loggedOut

      if (shouldReconnect) {
        startSock()
      } else {
        console.log('Sesi ter-logout')
      }
    }
  })

  return sock
}

startSock()
```

### Opsi percobaan ulang dan pairing

Selain opsi Baileys yang biasa, yang ini mengatur bagaimana socket menangani pesan yang tidak bisa didekripsi, pengiriman yang ditolak, dan pairing:

| Opsi | Bawaan | Fungsinya |
|---|---|---|
| `maxMsgRetryCount` | `3` | jumlah percobaan dekripsi yang diminta per pesan masuk |
| `retryRequestDelayMs` | `250` | jeda sebelum meminta pengirim mengenkripsi ulang |
| `maxRetryQueueSize` | `64` | jumlah pesan yang boleh mengantre untuk diulang sekaligus |
| `ackRetryDelayMs` | `750` | jeda sebelum mengirim ulang setelah nack yang bisa diulang |
| `maxAckRetryCount` | `3` | jumlah percobaan kirim ulang setelah nack yang bisa diulang |
| `pairingCodeTimeoutMs` | `180000` | berapa lama satu kode pairing tetap berlaku |

`maxRetryQueueSize` itu klep pengaman, bukan tombol throughput. Tanpa batas itu, ledakan pesan yang tidak bisa didekripsi akan mengantre tanpa henti dan menggelembungkan heap; di atas batasnya, kelebihannya di-ack tanpa diulang. Menaikkannya tidak menyelamatkan lebih banyak pesan — yang berperan di situ `retryRequestDelayMs`, dengan harga menekan pengirim lebih keras.

### Opsi socket

Semua yang diterima `makeWASocket`, beserta bawaannya:

| Opsi | Bawaan | Fungsinya |
|---|---|---|
| `auth` | — | wajib; auth state dari salah satu penyimpanan sesi di bawah |
| `logger` | instance pino | logger apa pun yang kompatibel dengan pino |
| `version` | versi WA Web yang dipaku | versi protokol yang diklaim socket |
| `browser` | `['Mac OS', 'Chrome', '14.4.1']` | nama yang tampil di Perangkat Tertaut |
| `markOnlineOnConnect` | `true` | setel `false` supaya notifikasi di ponsel tetap jalan |
| `syncFullHistory` | `true` | minta seluruh riwayat, bukan cuma potongan terbaru |
| `shouldSyncHistoryMessage` | `() => true` | putuskan per batch riwayat, disimpan atau tidak |
| `shouldIgnoreJid` | `() => false` | buang event dari jid yang cocok sebelum dipancarkan |
| `getMessage` | `async () => undefined` | sediakan pesan lama supaya socket bisa menjawab permintaan ulang |
| `cachedGroupMetadata` | `async () => undefined` | pakai ulang cache metadata grup milikmu sendiri |
| `emitOwnEvents` | `true` | pancarkan event untuk tindakan yang dilakukan perangkat ini |
| `AnchorGuard` | `false` | aktifkan proteksi anti-crash/anti-ban lewat paket `@rexxhayanasi/elaina-anchorguard` |
| `AnchorGuardConfig` | `{}` | opsi yang diteruskan ke AnchorGuard (lihat di bawah) |
| `fireInitQueries` | `true` | jalankan kueri awal (props, blocklist, privasi) |
| `generateHighQualityLinkPreview` | `true` | ambil thumbnail link preview yang lebih besar |
| `linkPreviewImageThumbnailWidth` | `192` | lebar thumbnail link preview |
| `connectTimeoutMs` | `20000` | batas waktu menyerah pada handshake socket |
| `keepAliveIntervalMs` | `15000` | selang ping |
| `defaultQueryTimeoutMs` | `60000` | batas waktu menyerah pada kueri iq |
| `countryCode` | `'US'` | petunjuk negara yang dikirim saat registrasi |
| `patchMessageBeforeSending` | identitas | kesempatan terakhir menulis ulang pesan sebelum direlay |
| `enableAutoSessionRecreation` | `true` | bangun ulang sesi Signal setelah gagal berulang kali |
| `enableRecentMessageCache` | `true` | simpan pesan keluar terbaru untuk menjawab permintaan ulang |
| `appStateMacVerification` | `{ patch: false, snapshot: false }` | verifikasi MAC app-state |
| `waWebSocketUrl` | endpoint WA Web | ganti URL socket |
| `customUploadHosts` | `[]` | host unggah media tambahan |
| `inlineSenderKeyDistribution` | `true` | bawa sender key distribution message di dalam tiap pesan grup, seperti yang dilakukan klien resmi; setel `false` supaya dikirim hanya sebagai pesan terpisah |
| `transactionOpts` | `{ maxCommitRetries: 10, delayBetweenTriesMs: 3000 }` | kebijakan ulang untuk transaksi app-state |
| `options` | `{}` | opsi axios untuk tiap permintaan HTTP (proxy, timeout, header) |
| `makeSignalRepository` | bawaan | ganti implementasi penyimpanan protokol Signal |

`getMessage` lebih penting daripada yang tersirat dari bawaannya: tanpa itu, penerima yang meminta pesan dikirim ulang tidak mendapat apa pun, dan pesannya tampil sebagai "menunggu pesan ini". Arahkan ke penyimpanan apa pun yang kamu punya.

### AnchorGuard (anti-crash / anti-ban)

Proteksi anti force-close dan anti spam-add tidak dibundel di dalam library; ia hidup sebagai paket terpisah [`@rexxhayanasi/elaina-anchorguard`](https://github.com/rexxzyid/Elaina-AnchorGuard). Pasang lalu aktifkan lewat toggle:

```bash
npm install @rexxhayanasi/elaina-anchorguard
```

```js
const sock = makeWASocket({
  auth: state,
  AnchorGuard: true,
  AnchorGuardConfig: {
    autoDelete: true,
    blockOnBug: true,
    revokeForEveryoneIfAdmin: true,
    kickOnBug: true,
    burstThreshold: 2,
    guardGroupAdds: true,
    metaAiNumbers: true,
    addWatchlist: []
  }
})
```

Saat `AnchorGuard: true`, socket otomatis memuat paketnya dan memasang guard (deteksi + hapus pesan crash, circuit-breaker burst, dan anti spam-add nomor Meta AI ke grup). Kalau paketnya belum terpasang, socket tetap jalan normal dan hanya mencatat peringatan. Instance guard tersedia di `sock.anchorGuard`. Semua opsi `AnchorGuardConfig` ada di README paket.

---

## 💾 Penyimpanan Sesi

Auth state menyimpan kredensial dan kunci Signal kamu. Kehilangannya berarti scan QR lagi; membocorkannya berarti orang lain bisa memakai akunmu. Paket ini membawa beberapa penyimpanan sekaligus, semuanya mengembalikan bentuk `{ state, saveCreds }` yang sama.

Mana pun yang kamu pilih, sambungkan `saveCreds` ke event `creds.update` — kalau tidak, tidak ada yang tersimpan:

```js
sock.ev.on('creds.update', saveCreds)
```

### Multi-berkas (bawaan)

Satu folder, satu berkas per kunci. Sederhana, tanpa dependensi, dan pilihan yang tepat untuk satu bot di satu mesin.

```js
import { useMultiFileAuthState } from 'shirokocode'

const { state, saveCreds } = await useMultiFileAuthState('./session')
```

Ia menulis banyak berkas kecil — akun yang sibuk menghasilkan ribuan berkas pre-key. Itu normal; menghapusnya di tengah sesi merusak sesinya.

### Satu berkas

Semuanya dalam satu berkas JSON. Lebih mudah dibackup atau dipindah antar host, tapi melambat begitu kumpulan kuncinya membesar karena seluruh berkas ditulis ulang setiap ada perubahan.

```js
import { useSingleFileAuthState } from 'shirokocode'

const { state, saveCreds } = await useSingleFileAuthState('./session.json')
```

### SQLite

Kunci disimpan di database sungguhan, jadi pembacaan bersamaan dan kumpulan kunci besar tetap cepat. Butuh `better-sqlite3` v11, v12, atau v13.

```bash
npm i better-sqlite3
```

```js
import { useSqliteAuthState } from 'shirokocode'

const { state, saveCreds } = await useSqliteAuthState({ dbPath: './session.db' })
```

Kalau bagian lain botmu sudah punya koneksi, serahkan koneksi itu saja:

```js
import Database from 'better-sqlite3'

const database = new Database('./bot.db')
const { state, saveCreds } = await useSqliteAuthState({ database })
```

Dua tabel dibuat saat pertama dipakai: `creds` dan `signal_keys`.

### PostgreSQL, MySQL, MongoDB, Redis

Untuk bot yang sudah menjalankan database, atau beberapa bot yang berbagi satu database. Masing-masing menerima koneksi yang sudah kamu punya atau detail untuk membuka koneksinya sendiri, dan masing-masing menyimpan barisnya di bawah satu nama `session`, jadi satu database bisa memuat banyak akun.

```bash
npm i pg        # PostgreSQL
npm i mysql2    # MySQL atau MariaDB
npm i mongodb   # MongoDB
npm i ioredis   # Redis (node-redis juga bisa)
```

```js
import {
    usePostgresAuthState,
    useMySQLAuthState,
    useMongoAuthState,
    useRedisAuthState
} from 'shirokocode'

const { state, saveCreds } = await usePostgresAuthState({
    connectionString: 'postgres://user:pass@localhost:5432/bot'
})

const { state, saveCreds } = await useMySQLAuthState({
    uri: 'mysql://user:pass@localhost:3306/bot'
})

const { state, saveCreds } = await useMongoAuthState({
    uri: 'mongodb://localhost:27017',
    dbName: 'bot'
})

const { state, saveCreds } = await useRedisAuthState({
    uri: 'redis://localhost:6379'
})
```

Serahkan koneksimu sendiri kalau bagian lain bot sudah punya, dan beri nama sesinya kalau beberapa akun berbagi database yang sama:

```js
import { Pool } from 'pg'

const pool = new Pool({ connectionString: process.env.DATABASE_URL })
const { state, saveCreds } = await usePostgresAuthState({ pool, session: 'sales-bot' })
```

`useMySQLAuthState` menerima `pool`, `useMongoAuthState` menerima `db` atau `collection`, dan `useRedisAuthState` menerima `client` — node-redis maupun ioredis dua-duanya diterima, nama perintahnya dideteksi saat start.

Keempatnya mengembalikan `clearAuth()` untuk menghapus sesi dan `close()` untuk melepas koneksi yang mereka buka sendiri; koneksi yang kamu serahkan tidak disentuh. `useSqliteAuthState` juga mengembalikan keduanya.

| Backend | Tempat kuncinya | Tabel atau key |
|---|---|---|
| PostgreSQL | satu tabel | `baileys_auth (session, type, id, value)` |
| MySQL | satu tabel | `baileys_auth (session, type, id, value)` |
| MongoDB | satu koleksi | `baileys_auth`, terindeks pada session + type + id |
| Redis | satu hash per jenis kunci | `baileys_auth:<session>:<type>` |

Ganti namanya dengan `table`, `collectionName`, atau `prefix`. Backend SQL menulis sekumpulan kunci di dalam satu transaksi, MongoDB memakai satu `bulkWrite`, dan Redis menyalurkannya lewat `MULTI`, jadi satu dekripsi yang menyimpan tiga puluh pre-key memakan satu perjalanan, bukan tiga puluh.

### NekoDB

Untuk bot yang state-nya sudah ada di NekoDB, supaya sesinya ikut bersama data yang lain.

```js
import { useNekoDBAuth } from 'shirokocode'

const { state, saveCreds } = await useNekoDBAuth(db)
```

Argumen pertama harus instance NekoDB yang sudah tersambung; koleksinya default ke `baileys_elaina_auth`. Beri argumen kedua untuk menyimpan beberapa sesi dalam satu database:

```js
const { state, saveCreds } = await useNekoDBAuth(db, 'my_sessions')
```

### Menyimpan Kunci Signal di Cache

Setiap penyimpanan membaca kunci dari disk atau database pada tiap dekripsi. Membungkus penyimpanan kunci dengan cache menghilangkan perjalanan itu:

```js
import makeWASocket, { makeCacheableSignalKeyStore, useMultiFileAuthState } from 'shirokocode'
import pino from 'pino'

const logger = pino({ level: 'silent' })
const { state, saveCreds } = await useMultiFileAuthState('./session')

const sock = makeWASocket({
  auth: {
    creds: state.creds,
    keys: makeCacheableSignalKeyStore(state.keys, logger)
  },
  logger
})
```

Layak dipakai di penyimpanan apa pun, dan hampir wajib di yang berbasis berkas untuk bot grup yang sibuk.

### Menyimpan Chat dan Pesan

Auth state menyimpan kunci, bukan percakapan. Untuk chat, kontak, dan riwayat pesan, pasang penyimpanan in-memory:

```js
import { makeInMemoryStore } from 'shirokocode'

const store = makeInMemoryStore({ logger })
store.readFromFile('./store.json')
setInterval(() => store.writeToFile('./store.json'), 10_000)

const sock = makeWASocket({
  auth: state,
  logger,
  getMessage: async (key) => (await store.loadMessage(key.remoteJid, key.id))?.message
})

store.bind(sock.ev)
```

Dari situ `store.chats`, `store.contacts`, `store.messages`, dan `store.groupMetadata` akan terus sinkron, dan `loadMessage` persis yang dibutuhkan `getMessage`. Ia hidup di memori, jadi ukur terhadap trafikmu — bot di grup besar akan terus menggembungkannya.

---

## 🔐 Kode Pairing

Kode pairing bisa diminta setelah socket dibuat.

```js
const phoneNumber = '6281234567890'

if (!state.creds.registered) {
  const code = await sock.requestPairingCode(phoneNumber)
  console.log('Kode pairing:', code)
}
```

Nomornya dinormalkan sebelum dipakai, jadi `+62 812-3456-7890` dan `6281234567890` itu permintaan yang sama. Yang ditolak adalah nomor yang mustahil valid: kurang dari 6 atau lebih dari 15 digit, atau diawali `0` — kode negara tidak pernah dimulai dengan nol, jadi `081234567890` itu bentuk lokal, bukan bentuk internasional yang diharapkan WhatsApp.

```js
await sock.requestPairingCode('081234567890')
// Boom 400: phoneNumber must be in international format:
// kode negara lalu nomor nasionalnya, hanya digit
```

### Permintaannya dikonfirmasi server

`requestPairingCode` menunggu jawaban WhatsApp dan baru kembali setelah server mendaftarkan kodenya. Penolakan dilempar, bukan ditelan, jadi kode yang kamu terima memang kode yang benar-benar diketahui server:

```js
try {
  const code = await sock.requestPairingCode(phoneNumber)
  console.log('Kode pairing:', code)
} catch (error) {
  console.log(error.message)   // misalnya rate-overlimit, not-allowed
  console.log(error.data)      // misalnya 429
}
```

Dua penolakan yang paling sering kamu temui: `rate-overlimit` — terlalu banyak percobaan, tunggu dulu sebelum mencoba lagi — dan varian not-allowed, artinya tautan-lewat-nomor-telepon tidak diaktifkan untuk akun itu.

### Satu kode dalam satu waktu

Respons pairing hanya bisa didekripsi oleh kunci yang menghasilkannya, jadi permintaan kedua saat yang pertama masih menggantung akan merusak yang pertama. Itu ditolak dengan `409`:

```js
try {
  await sock.requestPairingCode(phoneNumber)
} catch (error) {
  if (error.output?.statusCode === 409) {
    console.log('masih menggantung, sisa detik:', error.data.secondsLeft)
  }
}
```

Panggil `cancelPairingCode()` untuk meninggalkan percobaan yang menggantung lalu langsung meminta yang baru. Ia mengembalikan apakah memang ada yang dibatalkan:

```js
sock.cancelPairingCode()
const code = await sock.requestPairingCode(phoneNumber)
```

Pengamannya membersihkan diri sendiri begitu kodenya kedaluwarsa. WhatsApp merotasi kode pairing setiap 3 menit; sesuaikan dengan `pairingCodeTimeoutMs` kalau kamu butuh jendela lain.

### Kode Pairing Kustom

Kode pairing kustom harus berisi tepat **8 karakter**. Panjang lain dilempar sebelum permintaan dikirim ke server.

```js
const code = await sock.requestPairingCode(
  '6281234567890',
  'ELAINA01'
)

console.log(code)
```

Alur lengkapnya, dengan kode kustom dan sambung ulang setelah pairing berhasil:

```js
import makeWASocket, { useMultiFileAuthState, DisconnectReason } from 'shirokocode'
import pino from 'pino'

async function startSock() {
  const { state, saveCreds } = await useMultiFileAuthState('./session')
  const sock = makeWASocket({ auth: state, logger: pino({ level: 'silent' }) })
  sock.ev.on('creds.update', saveCreds)

  let requested = false
  sock.ev.on('connection.update', async ({ connection, lastDisconnect, qr }) => {
    // minta kode setelah server siap (muncul bersama event qr), bukan sebelum
    if (qr && !state.creds.registered && !requested) {
      requested = true
      const code = await sock.requestPairingCode('6281234567890', 'ELAINA01')
      console.log('Kode pairing:', code)
    }

    if (connection === 'close') {
      const status = lastDisconnect?.error?.output?.statusCode
      // setelah pairing berhasil WhatsApp memutus koneksi sekali (515); buat socket baru
      if (status === DisconnectReason.restartRequired) startSock()
    }
  })
}

startSock()
```

Di HP: **WhatsApp → Perangkat Tertaut → Tautkan perangkat → Tautkan dengan nomor telepon**, lalu masukkan kodenya.

Hal yang perlu diingat:

- Kode berlaku sesuai `pairingCodeTimeoutMs` (bawaan 3 menit). Setelah itu minta lagi.
- Kalau sesi setengah jadi tertinggal (kredensial terisi tetapi belum `registered`), hapus folder sesinya sebelum mengulang. Kalau tidak, socket mencoba login dengan sesi yang belum sah dan koneksinya diputus server.
- Kode kustom yang mudah ditebak, misalnya karakter berulang, mengurangi keacakan kodenya. Untuk bot yang berjalan sungguhan, lebih baik biarkan library membuat kode acak.
- Satu nomor bisa menautkan beberapa perangkat, tetapi jumlah perangkat tertaut di WhatsApp ada batasnya.

### Memeriksa pairing tanpa menyentuh bot yang jalan

`script/testpairing.js` menjalankan satu permintaan pairing ke direktori sesi sekali pakai, jadi kredensial bot yang sudah tersambung tidak pernah tertimpa:

```bash
node script/testpairing.js 6281234567890 --check-only
```

`--check-only` melaporkan apakah server menerima registrasinya dan tidak pernah mencetak kodenya — pakai itu di tempat mana pun yang outputnya bisa dibaca orang lain. Lepas flag-nya untuk mencetak kode dan menunggu penautannya selesai.

---

## 📩 Menerima Pesan

```js
sock.ev.on('messages.upsert', async ({ messages, type }) => {
  if (type !== 'notify') return

  const message = messages[0]
  if (!message?.message) return

  console.log('Dari:', message.key.remoteJid)
  console.log('Pesan:', message.message)
})
```

Mengambil teksnya secara sederhana:

```js
sock.ev.on('messages.upsert', async ({ messages }) => {
  const m = messages[0]
  if (!m?.message) return

  const text =
    m.message.conversation ||
    m.message.extendedTextMessage?.text ||
    m.message.imageMessage?.caption ||
    m.message.videoMessage?.caption ||
    ''

  console.log(text)
})
```

---

## 📡 Event

Semua yang dipancarkan socket, lewat `sock.ev`. Berlangganan satu-satu, atau sekaligus dengan `sock.ev.process`.

```js
sock.ev.process(async (events) => {
  if (events['messages.upsert']) { /* ... */ }
  if (events['connection.update']) { /* ... */ }
})
```

`process` memberimu satu objek per flush, bukan satu callback per event, sehingga ledakan sinkronisasi riwayat tidak menggempur handler-mu.

### Koneksi dan kredensial

| Event | Dipancarkan saat |
|---|---|
| `connection.update` | keadaan koneksi, QR, kode pairing, timelock reachout |
| `creds.update` | kredensial berubah — selalu sambungkan ini ke `saveCreds` |

### Pesan

| Event | Dipancarkan saat |
|---|---|
| `messages.upsert` | pesan baru atau tambahan, dengan `type: 'notify' \| 'append'` |
| `messages.update` | status, suntingan, pembaruan polling |
| `messages.delete` | pesan ditarik |
| `messages.reaction` | reaksi ditambah atau dihapus |
| `messages.media-update` | unggah ulang media selesai |
| `message-receipt.update` | tanda terkirim / dibaca |
| `message-capping.update` | kuota chat baru berubah |
| `messaging-history.set` | satu batch sinkronisasi riwayat datang |
| `messaging-history.status` | kemajuan sinkronisasi riwayat |

### Chat dan kontak

| Event | Dipancarkan saat |
|---|---|
| `chats.upsert` / `chats.update` / `chats.delete` | daftar chat berubah |
| `chats.lock` | satu chat dikunci atau dibuka |
| `contacts.upsert` / `contacts.update` | kontak berubah |
| `presence.update` | sedang menulis, merekam, online |
| `blocklist.update` | daftar blokir berubah |
| `settings.update` | pengaturan privasi atau akun berubah |
| `labels.edit` / `labels.association` | label bisnis |
| `lid-mapping.update` | satu nomor telepon dipetakan ke LID |

### Grup dan komunitas

| Event | Dipancarkan saat |
|---|---|
| `groups.upsert` / `groups.update` | metadata grup |
| `group-participants.update` | masuk, keluar, promote, demote |
| `group.join-request` | ada yang minta masuk |
| `group.member-tag.update` | label anggota berubah |

### Channel

| Event | Dipancarkan saat |
|---|---|
| `newsletter.reaction` | ada follower bereaksi |
| `newsletter.view` | penghitung tayangan bergerak |
| `newsletter-settings.update` | pengaturan channel berubah |
| `newsletter-participants.update` | admin dipromote atau didemote |
| `newsletter-admin-profile.update` | seorang admin mengubah profil channel-nya |

### Panggilan dan suara

| Event | Dipancarkan saat |
|---|---|
| `call` | panggilan masuk atau diperbarui |
| `voice.transcription` | satu pesan suara ditranskripsikan |
| `voice.command` | satu transkripsi cocok dengan frasa pemicu |

### Lain-lain

| Event | Dipancarkan saat |
|---|---|
| `event` | pesan acara dibuat atau diperbarui |
| `mex.notification` | notifikasi MEX yang belum dimodelkan library ini |

`mex.notification` itu pintu daruratnya: apa pun yang ditambahkan WhatsApp dan belum dimodelkan library ini tiba di situ beserta nama operasi dan payload mentahnya, jadi fitur baru tidak pernah hilang tanpa jejak.

---

## 🪪 Pengalamatan LID / PN / JID

Versi protokol WhatsApp yang baru bisa mengidentifikasi pengguna dengan alamat LID, bukan hanya JID nomor telepon. Jangan berasumsi setiap penanda pengguna yang masuk berakhiran `@s.whatsapp.net`.

Bentuk yang umum antara lain:

```text
6281234567890@s.whatsapp.net
123456789012345@lid
120363xxxxxxxxxx@g.us
123456789@newsletter
```

Untuk pesan masuk, periksa field key yang diberikan WhatsApp:

```js
const key = message.key

console.log('remoteJid:', key.remoteJid)
console.log('remoteJidAlt:', key.remoteJidAlt)
console.log('participant:', key.participant)
console.log('participantAlt:', key.participantAlt)
```

Kalau WhatsApp menyediakan PN/JID alternatif, `remoteJidAlt` atau `participantAlt` bisa dipakai aplikasi yang lebih suka JID nomor telepon. Tetap simpan LID aslinya juga, karena sebagian operasi protokol masih bisa menuntut alamat yang awalnya diberikan WhatsApp.

Pakai helper JID bawaan saat menormalkan penanda:

```js
import { jidDecode, jidEncode, jidNormalizedUser } from 'shirokocode'

const normalized = jidNormalizedUser(jid)
const decoded = jidDecode(jid)

console.log(normalized)
console.log(decoded)
```

> [!IMPORTANT]
> LID dan PN adalah dua bentuk alamat untuk akun yang sama **hanya** kalau WhatsApp menyediakan pemetaannya atau aplikasimu sudah tahu pemetaannya. Jangan membuat PN palsu dengan mengganti akhiran `@lid`.

---

## 💬 Mengirim Pesan

### Teks

```js
await sock.sendMessage(jid, {
  text: 'Salam dari Elaina 💜'
})
```

**View once untuk teks — sudah dibangun, tapi tergambar sebagai tidak didukung.** `ExtendedTextMessage` punya field `viewOnce`, dan klien Android membawa satu modul penuh di sekitarnya: `FMessageViewOnceText`, `ConversationRowViewOnceText`, `ViewOnceTextRowFactory`, satu `ViewOnceTextFragment` khusus, plus penghitungnya sendiri `VIEW_ONCE_TEXT_MESSAGES_SENT` / `_RECEIVED` / `_OPENED`. Encoder klien itu sendiri menyetel `extendedTextMessage.viewOnce` lalu membungkus hasilnya di `viewOnceMessageV2Extension`.

`sendMessage(jid, { text, viewOnceV2Extension: true })` menghasilkan bentuk itu persis:

```js
{ viewOnceMessageV2Extension: { message: { extendedTextMessage: { text, viewOnce: true } } } }
```

**Diukur di perangkat 2.26.34, yang tampil tetap "kamu menerima pesan yang tidak didukung versi WhatsApp-mu."** Payload-nya sama dengan yang ditulis klien untuk dirinya sendiri, jadi bentuknya bukan masalahnya — fiturnya ada di binary tapi belum hidup untuk pengirim biasa di build itu. Anggap belum tersedia sampai ada perangkat yang membuktikan sebaliknya.

`viewOnce: true` dan `viewOnceV2: true` membungkusnya di `viewOnceMessage` / `viewOnceMessageV2`; itu pembungkus yang dipakai media. Field `conversation` yang polos tidak bisa membawa semua ini — ia cuma string tanpa tempat untuk menaruh flag-nya — jadi teksnya harus berjalan sebagai `extendedTextMessage`, dan fork ini selalu begitu.

### Mention (orang & grup)

**Mention orang** — taruh `@<nomor>` di teks dan daftarkan JID lengkapnya di `mentions`:

```js
await sock.sendMessage(jid, {
  text: 'Halo @628123456789',
  mentions: ['628123456789@s.whatsapp.net']
})
```

`mentionAll: true` menyetel `contextInfo.nonJidMentions = 1` untuk pola mention-semua.

**Mention grup** — sebut seluruh grup sebagai chip yang bisa diklik. WhatsApp mencocokkan token `@<groupJid>@g.us` di teks (regex klien: `/@\d+@g.us/`), lalu menggantinya di layar dengan `groupSubject`. Fork ini menyisipkan token itu otomatis kalau belum ada, jadi cukup:

```js
await sock.sendMessage(jid, {
  text: 'Cek grup ini',
  groupMentions: [{ groupJid: '120363XXXXXXXXXXXX@g.us', groupSubject: 'Nama Grup' }]
})
```

Hasil wire: `text` menjadi `Cek grup ini @120363XXXXXXXXXXXX@g.us`, dan penerima melihat `Cek grup ini @Nama Grup` yang bisa diklik. Catatan:

- `groupJid` dinormalisasi otomatis, boleh diisi full jid (`...@g.us`) atau nomornya saja.
- Kalau kamu sudah menaruh token `@<groupJid>@g.us` sendiri di teks, ia tidak digandakan.
- `groupSubject` adalah label yang **ditampilkan**, bukan yang dicocokkan — token di teks tetap memakai JID.
- Bisa digabung dengan media (dipasang ke `caption`) dan dengan `mentions` biasa dalam satu pesan.

### Teruskan dari channel (forwardedNewsletter)

Repost konten channel dengan label **"Diteruskan dari [Nama Channel]"**. Menyetel `contextInfo.forwardedNewsletterMessageInfo` dan menandai `isForwarded`:

```js
await sock.sendMessage(jid, {
  text: 'Repost dari channel',
  forwardedNewsletter: {
    newsletterJid: '120363XXXXXXXXXXXX@newsletter',
    serverMessageId: 42,
    newsletterName: 'Nama Channel',
    contentType: 0
  }
})
```

- `newsletterJid` wajib; sisanya opsional.
- `contentType`: `0` = DEFAULT, `1` = CAROUSEL.
- Bekerja pada teks maupun media (dipasang ke tipe pesan yang dibuat).

### Gambar

```js
await sock.sendMessage(jid, {
  image: { url: 'https://example.com/image.jpg' },
  caption: 'Gambar Elaina'
})
```

### Video

```js
await sock.sendMessage(jid, {
  video: { url: 'https://example.com/video.mp4' },
  caption: 'Video Elaina'
})
```

### Dokumen

```js
await sock.sendMessage(jid, {
  document: { url: 'https://example.com/file.pdf' },
  fileName: 'dokumen.pdf',
  mimetype: 'application/pdf'
})
```

### Lokasi

```js
await sock.sendMessage(jid, {
  location: {
    degreesLatitude: -6.200000,
    degreesLongitude: 106.816666,
    name: 'Jakarta',
    address: 'Jakarta, Indonesia'
  }
})
```

### Polling

```js
await sock.sendMessage(jid, {
  poll: {
    name: 'Pilih satu',
    values: ['Opsi A', 'Opsi B', 'Opsi C'],
    selectableCount: 1
  }
})
```

#### Pengaturan polling

Setiap sakelar yang ditampilkan WhatsApp di composer polling-nya sendiri tersedia di sini. Nama opsinya tidak sama dengan nama field protobuf-nya, jadi keduanya didaftar bersebelahan:

| Opsi | Field protobuf | Bawaan | Fungsinya |
|---|---|---|---|
| `selectableCount` | `selectableOptionsCount` | `1` | berapa jawaban yang boleh dipilih satu orang |
| `hideVoter` | `hideParticipantName` | `false` | menyembunyikan siapa memilih apa |
| `canAddOption` | `allowAddOption` | `false` | mengizinkan penerima menambah opsinya sendiri |
| `endDate` | `endTime` | tidak ada | `Date` yang setelahnya polling ditutup |

> **Empat opsi ini digerbangi di akun penerima.** WhatsApp memeriksa masing-masing terhadap flag yang dikendalikan server, dan kalau flag-nya mati, penerima bukan cuma mengabaikan pengaturannya — **seluruh polling** tergambar sebagai *"Kamu menerima pesan yang tidak didukung versi WhatsApp-mu"*. Gambar opsinya direlay terpisah, jadi polling yang gagal bisa kelihatan seperti hanya gambarnya yang sampai.
>
> Yang diperiksa itu *keberadaan* field-nya, bukan nilainya. Itu sebabnya library ini menghilangkan `hideParticipantName` dan `allowAddOption` sama sekali kalau kamu tidak menyalakannya, bukan mengirim `false`.
>
> `canAddOption` paling jarang tersedia di antara keempatnya: WhatsApp Web sama sekali tidak punya gerbang pengiriman untuknya, artinya composer-nya sendiri tidak pernah menawarkannya, dan flag penerimanya `poll_add_option_receiving_enabled` masih default mati. Anggap eksperimental. `selectableCount` satu-satunya pengaturan yang tidak pernah digerbangi.
>
> Untuk tahu apa yang didukung sebuah akun, kirim satu polling per pengaturan lalu lihat mana yang tiba sebagai polling sungguhan.

`hideVoter` dan `endDate` jalan di polling foto juga. Semua versi polling membawa `PollCreationMessage` yang sama, jadi `pollCreationMessageV3` memegang field-field itu persis seperti V6, dan penerima membacanya dari versi mana pun yang datang — tapi gambar opsinya hanya menempel di V3. Karena itu library ini menahan polling foto di V3 dan menyimpan V6 untuk polling teks:

| Polling | Versi yang dikirim |
|---|---|
| ada opsi yang membawa `image` | V3, lengkap dengan pengaturannya |
| opsi teks + `hideVoter` / `endDate` | V6 |
| opsi teks, satu jawaban | V3 |
| opsi teks, beberapa jawaban | `pollCreationMessage` |

`canAddOption` tetap jadi pengecualian: ia menggagalkan seluruh polling di mana pun flag penerimanya mati, ada gambar atau tidak.

```js
 await conn.sendMessage(jid, {
  poll: {
    name: 'Yang mana yang enak?',
    values: [
  { name: 'Nasi Padang', image: { url: global.elaina } },
  { name: 'Nasi Goreng', image: { url: global.elaina } }
],
    selectableCount: 1,
    hideVoter: true,
    endDate: new Date(Date.now() + 24 * 60 * 60 * 1000)
  }
})
```

`canAddOption` sengaja tidak dimasukkan ke contohnya — tambahkan hanya setelah kamu memastikan penerimanya mendukung, karena itu yang paling mungkin mengubah seluruh polling jadi placeholder tidak didukung.

Opsi teks dan opsi gambar bisa dicampur dalam satu polling, persis seperti yang diizinkan composer. Satu opsi yang membawa `image` mengubah polling itu jadi [polling foto](#polling-foto); begitu `canAddOption` disetel, penerima bisa memperluasnya lewat [Menambah Opsi Polling](#menambah-opsi-polling).

`endDate` menerima `Date`, bukan timestamp — ia dikonversi ke milidetik epoch saat dikirim.

Polling foto memang tergambar di grup maupun chat satu lawan satu — klien ponsel menerimanya di sana.

Dua catatan yang perlu diketahui. Penerima WhatsApp **Web** lebih ketat daripada ponsel. Gerbangnya, yang dibaca dari bundle Web, kira-kira begini — ini kode WhatsApp, bukan ekspor library ini, jadi tidak ada yang bisa diimpor atau dipanggil dari sini:

```text
isPhotoPollReceiverEnabled(msg) =
  isNewsletterMsg({ from: msg.from, to: msg.to }) && isNewsletterPhotoPollsReceiverEnabled()
```

Dengan kata lain, Web hanya menerima polling foto di dalam channel, jadi polling foto yang kelihatan benar di ponsel bisa tampil tidak didukung di sesi browser. Dan mencampur opsi gambar dengan `hideVoter` atau `endDate` memindahkan pesannya ke `pollCreationMessageV6`; kalau gambarnya berhenti muncul setelah kamu menambahkan sakelar itu, kirim polling fotonya tanpa keduanya.

---

## 📰 External Ad Reply

`externalAdReply` bisa ditempelkan lewat `contextInfo` kalau kamu mau kartu bergaya link preview WhatsApp yang standar.

```js
await sock.sendMessage(jid, {
  text: 'Elaina Baileys',
  contextInfo: {
    externalAdReply: {
      title: 'Elaina Baileys',
      body: 'Library WhatsApp Multi-Device modern',
      mediaType: 1,
      thumbnailUrl: 'https://example.com/elaina.jpg',
      sourceUrl: 'https://www.npmjs.com/package/shirokocode',
      renderLargerThumbnail: true,
      showAdAttribution: false
    }
  }
})
```

Payload-nya juga bisa diserahkan ke builder lewat `.setContextInfo(...)` kalau builder-nya mendukung context info.

Ada juga bentuk singkat yang duduk di sebelah konten, bukan di dalam `contextInfo`:

```js
await sock.sendMessage(jid, {
  text: 'Elaina Baileys',
  externalAdReply: {
    title: 'Elaina Baileys',
    body: 'Library WhatsApp Multi-Device modern',
    thumbnail: await fs.promises.readFile('./cover.jpg'),
    url: 'https://www.npmjs.com/package/shirokocode',
    largeThumbnail: true
  }
})
```

`url` di situ mengisi `sourceUrl`, yaitu tautan yang dibuka kartunya. Itu bukan gambar, jadi tidak lagi disalin ke `thumbnailUrl` atau `mediaUrl` — keduanya kunci terpisah yang kamu setel sendiri kalau gambarnya memang diambil lewat jaringan. Beri kartunya salah satu: buffer `thumbnail` inline atau `thumbnailUrl`; tanpa keduanya, kartunya tergambar tanpa gambar dan satu peringatan masuk ke logger.

### Kenapa kartunya bisa tidak muncul sama sekali

Field-nya masih hidup — build WhatsApp sekarang tetap mem-parse `externalAdReply` dan tetap menelusurinya saat validasi. Yang berubah ada di sisi penerima. Kedua klien membuang **seluruh pesannya**, bukan cuma kartunya, kalau tiba di akun konsumer. WA Web:

```js
if (!isSMB() && !getIsSentByMe(t) && r != null
    && getABPropConfigValue("ctwa_suppress_message_with_external_ad_reply_consumer_db_level_enabled"))
  throw new MessageValidationError("This is a spam message sent to consumer number with externalAdReply", INVALID_MESSAGE)
```

Android punya gerbang yang sama, dicatat sebagai `ctwa-message-suppressed-external-ad-reply` di sebelah "message suppressed due to ExternalAdReply, mitigation enabled" di `CoreMessageStore`, tepat sebelum pesannya dibuang dan diganti placeholder.

Baca ketiga syaratnya:

- `!isSMB()` — penerima WhatsApp Business tetap melihat kartunya. Hanya WhatsApp konsumer yang membuangnya.
- `!getIsSentByMe` — salinanmu sendiri di perangkatmu sendiri dikecualikan. Itu sebabnya satu kartu bisa kelihatan sempurna di ponsel pengirim sementara tidak ada orang lain yang menerima pesannya.
- AB prop-nya — dikendalikan server per akun, jadi payload yang sama bisa jalan untuk satu penerima dan hilang untuk yang lain, dan bisa mulai gagal tanpa satu baris kodemu berubah.

Tidak ada isi payload yang mengubah ini. Ini bukan soal `mediaType` yang benar, thumbnail yang valid, atau `showAdAttribution`; pesannya dibuang setelah didekripsi, sebelum digambar. Kalau kartunya yang membawa isi pesanmu, kirim isi itu di badan pesan juga supaya pesannya tetap berguna sendiri.

Bawaan prop ini di tabel klien `false`, jadi ini tidak aktif di mana-mana — dinyalakan per akun dari server. Pastikan dulu sebelum berasumsi: kirim kartu yang sama ke nomor WhatsApp Business. Kalau salinan Business menampilkan kartunya dan salinan konsumer tidak menampilkan pesan sama sekali, itu gerbang ini. Kalau dua-duanya tidak menampilkan kartu tapi dua-duanya menampilkan pesannya, berarti kartunya sendiri yang cacat dan [Kartu Rich Link](#-kartu-rich-link) bukan yang kamu butuhkan — periksa thumbnail-nya dulu.

### Click-to-WhatsApp, bentuk yang benar-benar dikirim saat iklan diklik

Contoh di atas memakai `externalAdReply` sebagai hiasan. Click-to-WhatsApp adalah tujuan asli field ini dibangun: seseorang mengetuk iklan di Facebook atau Instagram, WhatsApp terbuka di thread pengiklan, dan pesan pertama yang dikirim orang itu membawa iklan asalnya. Kunci-kunci tambahan itulah yang dibiarkan kosong oleh kartu hiasan.

```js
import { proto } from 'shirokocode'

await sock.sendMessage(jid, {
  text: 'Halo, saya mau tanya soal promonya',
  contextInfo: {
    conversionSource: 'FB_Ads',
    conversionData: Buffer.from('120210000000000000'),
    conversionDelaySeconds: 3,
    externalAdReply: {
      sourceType: 'ad',
      sourceId: '120210000000000000',
      sourceUrl: 'https://fb.me/1a2b3c4d5e',
      sourceApp: 'facebook',
      ctwaClid: 'AbQ1kZ8xR2mNpL7vT0yUwE',
      title: 'Diskon 50% Semua Menu',
      body: 'Berlaku sampai akhir bulan',
      mediaType: proto.ContextInfo.ExternalAdReplyInfo.MediaType.IMAGE,
      thumbnailUrl: 'https://example.com/promo.jpg',
      renderLargerThumbnail: true,
      showAdAttribution: true,
      containsAutoReply: true,
      automatedGreetingMessageShown: true,
      greetingMessageBody: 'Halo, saya mau tanya soal promonya',
      ctaPayload: 'promo_bulan_ini',
      adType: proto.ContextInfo.ExternalAdReplyInfo.AdType.CTWA,
      containsCtwaFlowsAutoLabel: true
    }
  }
})
```

Kegunaan tiap kunci yang khusus CTWA:

| Kunci | Artinya |
|---|---|
| `contextInfo.conversionSource` | permukaan mana yang menghasilkan kliknya. `FB_Ads` adalah nilai yang ditulis klien itu sendiri |
| `contextInfo.conversionData` | byte opaque yang dikembalikan ke pengiklan untuk atribusi — dalam praktiknya id iklannya. `ctwaPayload` (55) mengalahkan yang ini kalau `ctwaSignals` juga disetel |
| `contextInfo.conversionDelaySeconds` | jumlah detik antara ketukan iklan dan pengirimannya. Ini field **20**, bukan `entryPointConversionDelaySeconds` (31) — parser CTWA hanya membaca 20 |
| `sourceType` | `"ad"` untuk iklan, `"post"` untuk postingan organik |
| `sourceId` | id iklan atau postingannya |
| `ctwaClid` | id klik yang mengikat percakapan ini ke satu klik iklan |
| `sourceApp` | `"facebook"`, `"instagram"`, … |
| `containsAutoReply` / `greetingMessageBody` | sapaan yang sudah terisi dari iklannya, dan apakah pengirim melihatnya |
| `ctaPayload` | payload call-to-action iklannya, kamu yang menentukan |
| `adType` | `CTWA` (0) atau `CAWC` (1) |
| `containsCtwaFlowsAutoLabel` | baru di revisi `1047203841`: thread-nya membawa auto-label CTWA Flows |

`AdType.CTWA` bernilai `0`, jadi protobuf tidak menuliskannya ke wire dan ia terbaca balik sebagai `0` — itu nilai bawaannya, bukan field yang hilang.

### Kartu dan label "via ad" itu dua hal berbeda

Saat diterima, klien melipat `contextInfo` menjadi `ctwaContext` pada pesannya, dan hanya sebagian kunci di atas yang selamat dalam perjalanan itu:

```js
n.alwaysShowAdAttribution = contextInfo.alwaysShowAdAttribution
n.conversionSource        = contextInfo.conversionSource
n.conversionDelaySeconds  = contextInfo.conversionDelaySeconds
n.conversionData          = ctwaSignals != null && ctwaPayload != null ? ctwaPayload : conversionData
const d = contextInfo.externalAdReply
if (d != null) {
  n.sourceUrl = d.sourceUrl, n.title = d.title, n.description = d.body
  n.thumbnail = decodeBytes(d.thumbnail), n.thumbnailUrl = d.thumbnailUrl
  n.mediaType = d.mediaType, n.mediaUrl = d.mediaUrl
  n.isSuspiciousLink = findLink(d.sourceUrl).suspiciousCharacters.size > 0
  // lalu sourceApp, dan greetingMessageBody / automatedGreetingMessageShown / ctaPayload
  // hanya kalau isWamoAGMIntegrationEnabled(d.sourceApp)
}
```

`sourceType`, `sourceId`, dan `ctwaClid` **tidak** disalin ke `ctwaContext` — mereka ikut untuk keperluan atribusi, tidak menggambar apa pun.

**Kartunya** — gambar, judul, subjudul — lalu digambar dengan syarat yang tidak menyebut Business maupun AB prop mana pun:

```js
if (ctwaContext == null
    || ctwaContext.sourceUrl == null
    || ctwaContext.mediaType === MediaType.NONE
    || (ctwaContext.adContextPreviewDismissed === true && isHideAdContextIfSoftDismissed()))
  return null
```

Jadi akun konsumer biasa memang menggambarnya, selama `sourceUrl` disetel dan `mediaType` bernilai `IMAGE` atau `VIDEO`. `mediaType: 0` tidak menggambar apa pun.

**Label "Message via ad"** itu elemen terpisah, dan ia bertumpu pada `contextInfo.alwaysShowAdAttribution` (field **48**) — bukan `externalAdReply.showAdAttribution`, yang merupakan field lain dan tidak pernah dibaca labelnya. Satu titik render memeriksa field-nya saja; satu lagi lewat `shouldShowAdAttribution`, yang menambahkan `isSMB() || getABPropConfigValue("wa_ctwa_web_thread_ad_attribution_enabled")` (`2898`, bawaan `false`) dan menolak langsung untuk pesan yang diteruskan.

### Jangan pernah menyetel `alwaysShowAdAttribution` dari bot

Menyetelnya mengorbankan seluruh pesanmu, tanpa prop apa pun terlibat:

```js
function D(msg) {
  const n = msg.ctwaContext?.alwaysShowAdAttribution
  if (!isSMB() && !isMeAccount(getSender(msg)) && n === true)
    throw new MessageValidationError("This is a spam message sent to consumer number with 'Message Via Ad' header", INVALID_MESSAGE)
}
```

Tanpa AB prop, tanpa rollout — penerima konsumer selalu membuang pesan apa pun yang membawa flag itu dari siapa pun kecuali dirinya sendiri. Ia berada di modul yang sama dengan penekanan `externalAdReply` yang didokumentasikan di atas, dan keduanya terbagi rapi:

| Yang kamu kirim | Penerima konsumer |
|---|---|
| `externalAdReply` dengan `sourceUrl` + `mediaType` 1/2 | kartunya tergambar |
| `externalAdReply`, prop `21819` aktif untuk akun itu | seluruh pesan dibuang (dikendalikan server, bawaan mati) |
| `contextInfo.alwaysShowAdAttribution: true` | seluruh pesan dibuang, **selalu** |

Jadi paruh kartu dari CTWA itu biasa dan aman; paruh atribusi iklannya memang untuk akun Business.

---

## 🔗 Kartu Rich Link

Kartu yang digambar WhatsApp sendiri untuk sebuah tautan. Gambar besar, judul, dan subjudulnya sama dengan `externalAdReply`, tapi dibangun dari `extendedTextMessage`, yaitu link preview biasa yang dikirim semua pengguna sepanjang hari — tanpa field iklan, jadi penekanan di atas tidak bisa menyentuhnya.

```js
await sock.sendMessage(jid, {
  richLink: {
    text: 'dengerin ini',
    url: 'https://example.com/track',
    title: 'Judul Lagu',
    description: 'Penyanyi',
    image: { url: './sampul.jpg' }
  }
})
```

`url` wajib. `text` adalah pesanmu; tautannya ditambahkan ke situ kalau belum ada di dalamnya, karena klien hanya menggambar preview untuk tautan yang ada di badan pesan. Hilangkan `text` dan tautannya yang menjadi badan pesan.

`image` bagian yang melakukan pekerjaannya. Composer WhatsApp sendiri tidak menaruh gambarnya di dalam pesan — ia mengunggahnya ke server media sebagai blob `thumbnail-link` lalu mengirim kuncinya, sehingga penerima mengunduh dan mendekripsi sampul ukuran penuh. Itulah yang membuat preview-nya besar, bukan kotak kecil, dan itu yang dilakukan di sini:

| yang dikirim ke wire | dari |
| --- | --- |
| `jpegThumbnail` | salinan inline 192px, ditampilkan selama unduhan berjalan |
| `thumbnailDirectPath`, `mediaKey`, `mediaKeyTimestamp` | hasil unggahan |
| `thumbnailSha256`, `thumbnailEncSha256` | hasil unggahan |
| `thumbnailWidth`, `thumbnailHeight` | ukuran gambar yang benar-benar dienkode |

Dua yang terakhir bukan hiasan. Pengaman klien itu sendiri begini:

```js
var n = !!(e.thumbnailDirectPath || e.thumbnailHQ) && e.thumbnailHeight != null && e.thumbnailWidth != null;
if (!n) return false;
```

Kalau salah satu dimensinya hilang, ia menggambar kartu kecil dan tidak pernah mengunduh blob-nya, dan perbandingan keduanya menentukan bubble potret atau lanskap. Karena itu dimensinya di sini diukur dari byte yang sudah dienkode, bukan dari sumbernya: gambar yang lebih lebar dari targetnya diperkecil, gambar yang sudah lebih sempit dibiarkan apa adanya, bukan ditarik sampai 640 lalu jadi kabur. Kalau tidak ada library gambar yang terpasang, tidak ada yang bisa diukur, jadi tidak ada unggahan sama sekali dan kamu dapat kartu kecil — unggahan tanpa dimensi di sebelahnya adalah unggahan yang akan ditolak klien.

Beri `large: false` kalau memang mau kartu kecil; itu melewati unggahannya juga. `thumbnailWidth` mengubah angka 640; `previewType` menerima `proto.Message.ExtendedTextMessage.PreviewType` kalau kamu mau `VIDEO` untuk tautan yang diputar inline. Kunci lain apa pun diteruskan ke pesannya, jadi `contextInfo` jalan seperti biasa.

Satu kasus di mana kartu besar ditolak apa pun yang kamu kirim: di status, klien juga menuntut `thumbnailWidth / thumbnailHeight >= 1.4`, jadi sampul potret atau persegi jatuh ke kartu kecil di situ.

Kalau kamu sudah punya pipeline preview sendiri, `linkPreview` menerima `image` yang sama dan mengunggahnya dengan cara yang sama:

```js
await sock.sendMessage(jid, {
  text: 'lihat https://example.com/a',
  linkPreview: {
    'matched-text': 'https://example.com/a',
    title: 'Judul',
    description: 'Keterangan',
    image: { url: './gambar.jpg' }
  }
})
```

`linkPreview` juga menerima `large: false` untuk kartu kecil, dan ia sama sekali tidak butuh tautannya ada di teksmu:

```js
await sock.sendMessage(jid, {
  text: 'tidak ada tautan di sini',
  linkPreview: {
    'matched-text': 'https://example.com',
    title: 'Judul',
    description: 'Keterangan',
    image: { url: './gambar.jpg' }
  }
})
```

Klien memutuskan sebuah pesan membawa preview lewat `isUrlExtendedTextMessage`, yaitu `!!matchedText || !!description || !!title` — badan pesannya tidak pernah dilihat. Jadi kartunya tergambar, mengetuknya membuka `matchedText`, dan chat-nya hanya menampilkan kata-katamu. `richLink` menambahkan tautannya karena link preview normalnya milik sebuah tautan yang bisa dilihat pembaca; kalau kamu mau kartunya tanpa itu, pakai `linkPreview` langsung.

Fungsi `upload` harus tersedia untuk kartu besar, karena thumbnail-nya memang benar-benar diunggah — mengirim lewat socket sudah memberimu itu. Library gambar (`sharp`, `@napi-rs/image`, atau `jimp`) yang mengukur dan menskalakan sampulnya, dan tanpa itu kartunya selalu yang kecil.

---

# 🧱 MessageBuilder Terintegrasi

MessageBuilder v4.7 sudah disertakan langsung di dalam `shirokocode`.

### Satu impor, seluruh builder

Permukaan builder-nya terdiri dari 212 nama yang tersebar di empat modul, dan itulah kenapa satu bot bisa berakhir dengan satu paragraf impor cuma untuk menggambar satu kartu. `MB` (nama panjangnya: `MessageBuilder`) membawa semuanya — kelima kelas builder, semua pabrik section dan item, semua enum, pemeriksa native flow, helper tanda tangan. Tidak ada lagi yang perlu ikut di baris impor:

```js
import { MB } from 'shirokocode'

await new MB.Button(sock)
  .setTitle('Elaina Menu')
  .addReply('Ping', 'ping')
  .send(jid)

const rich = new MB.AIRich(sock)
rich.addText('*Laporan*')
rich.addSection(MB.dividerSection())
rich.addSection(MB.taskSection({ taskId: 'job-1', title: 'Rendering', status: MB.TaskStatus.RUNNING }))
await rich.send(jid)

MB.checkNativeFlowButtons([{ name: 'single_select' }])
```

Tiap anggota `MB` adalah fungsi yang sama dengan named export-nya, bukan salinan, jadi tidak ada yang berubah kalau kamu sudah mengimpornya satu-satu — `MB.dividerSection === dividerSection`. Kelas builder-nya juga membawa anggota yang sama sebagai static (`AIRich.dividerSection`, `Button.checkNativeFlowButtons`), yang berguna kalau kelasnya sudah jadi satu-satunya yang kamu impor.

Semua contoh di bab ini ditulis seperti itu, `MB` dan tidak ada yang lain, sampai ke halaman A2UI dan mini app HTML. Daftar panjangnya masih jalan dan tidak ada yang dideprekasi, jadi bot yang sudah ada tidak perlu diubah:

```js
import {
  Button,
  ButtonV2,
  Carousel,
  AIRich,
  Toolkit,
  MessageBuilder,
  MB,
  MESSAGE_BUILDER_VERSION,
  AIRichError,
  ItemNotFoundError,
  DuplicateIdError,
  InvalidTargetError,
  ContentValidationError
} from 'shirokocode'
```

---

## 💸 Split Payment dan Pengingat

Dua-duanya tergambar di Android sebagai bubble-nya sendiri. Nominalnya angka manusia — nilai di wire diskalakan dengan `offset` (bawaan 1000), dan menyerahkan angka yang sudah diskalakan dengan tangan membuat tagihannya seribu kali lipat.

```js
import { SplitPaymentStatus, ReminderFrequency } from 'shirokocode'

await sock.sendMessage(jid, {
  splitPayment: {
    splitId: 'makan-01',
    total: 150000,
    currency: 'IDR',
    description: 'Makan bareng',
    requesterJid: '628xxxx@s.whatsapp.net',
    participants: [
      { jid: '6281xxxx@s.whatsapp.net', amount: 50000 },
      { jid: '6282xxxx@s.whatsapp.net', amount: 100000, status: SplitPaymentStatus.PAID }
    ]
  }
})

await sock.sendMessage(jid, {
  splitPaymentUpdate: { splitId: 'makan-01', participantJid: '6281xxxx@s.whatsapp.net' }
})

await sock.sendMessage(jid, {
  paymentReminder: {
    reminderId: 'sewa-01',
    description: 'Sewa bulanan',
    amount: 500000,
    currency: 'IDR',
    frequency: ReminderFrequency.MONTHLY
  }
})
```

`splitId` wajib, dan itulah yang disebut pesan pembaruannya nanti. Peserta default ke `PENDING` dan `createdAt` dicap untukmu. Pengingatnya default ke `ACTIVE` dan menerima `WEEKLY`, `BI_WEEKLY`, `MONTHLY`, atau `QUARTERLY`; `payeeVpa`, `payeeJid`, dan `payerJid` ada untuk alur UPI.

Baca kembali dengan `readSplitPayment(msg)` dan `readPaymentReminder(msg)`, yang mengembalikan `null` untuk apa pun selain itu dan menyerahkan nominalnya sebagai angka manusia. `money(amount, code)` dan `readMoney(value)` melakukan penskalaannya sendiri kalau kamu butuh di tempat lain.

Ini pesan biasa yang dikirim akunmu sendiri, tampil di bawah namamu sendiri — tidak memindahkan uang dan bukan permintaan pembayaran yang ditindaklanjuti jaringan. Anggap kartu split ini sebagai catatan, karena memang itu.

## 📊 Gaya Link Preview di Status

`statusLinkPreviewMetadata` duduk di bagian atas pesan, di sebelah teksnya, dan memberi tahu status kartu link preview mana yang harus digambar:

```js
await sock.sendMessage('status@broadcast', {
  text: 'baca ini https://example.com/artikel',
  statusLinkPreview: { style: 1 }
})
```

Klien tidak menerbitkan nama apa pun untuk nilai-nilai ini, jadi di sini angkanya diteruskan apa adanya ketimbang mengarang enum — `statusLinkPreview: 1` saja hasilnya sama. Style negatif atau bukan bilangan bulat ditolak.

## 🎬 Membaca Social Link Preview

Kalau klien Meta sendiri mengirim link preview untuk reel atau postingan, mereka menempelkan node tambahan di sebelah judul dan thumbnail yang biasa: `linkPreviewMetadata` berisi jenis postingan, video inline, dan durasinya, plus `endCardTiles` dan `videoContentUrl`. `readSocialPreview(msg)` menarik semua itu kembali keluar, dan mengembalikan `null` untuk pesan yang tidak membawa satu pun di antaranya.

```js
import { readSocialPreview } from 'shirokocode'

sock.ev.on('messages.upsert', ({ messages }) => {
  for (const msg of messages) {
    const social = readSocialPreview(msg)
    if (social) console.log(social.postType, social.videoUrl, social.endCards)
  }
})
```

**Di sini sengaja tidak ada resep sisi pengirim.** `socialPreview` dan `videoEndCard` masih ada dan masih terenkode dengan benar, tapi sampai revisi `1047301412` tidak ada yang menggambarnya dari pesan yang kamu kirim, jadi mendokumentasikannya sebagai cara membuat kartu berarti mendokumentasikan pesan yang tiba kosong.

Buktinya, supaya kamu tidak perlu menurunkannya ulang: di WA Web, pemeta proto-ke-model untuk `extendedTextMessage` menyalin `matchedText`, `description`, `title`, `jpegThumbnail`, `previewType`, `doNotPlayInline`, `mediaKey`, `mediaKeyTimestamp`, `thumbnailDirectPath`, `thumbnailSha256`, dan `thumbnailEncSha256` — tidak ada yang lain. `linkPreviewMetadata`, `endCardTiles`, dan `videoContentUrl` dibuang di perbatasan itu sebelum ada komponen yang bisa membacanya, dan hitungan pembacaan langsung di seluruh bundle sepakat: `matchedText` 66, `thumbnailDirectPath` 51, ketiga itu **0** masing-masing. Di aplikasi, `endCardTiles_` sama sekali tidak ada di dex mana pun, jadi tile-nya bahkan tidak bisa didekode di sana.

Untuk kartu yang memang tergambar, dengan thumbnail besar dan tanpa tautan yang ditempel di badan pesan, pakai [Kartu Rich Link](#-kartu-rich-link) atau opsi `linkPreview` pada pesan teks biasa.

## 🔘 Button

Builder `Button` dipakai untuk pesan interaktif native-flow.

### Quick Reply + URL + Copy

```js
import { MB } from 'shirokocode'

const message = new MB.Button(sock)
  .setTitle('Shiroko Menu')
  .setBody('Pilih salah satu di bawah.')
  .setFooter('ShirokoCode')
  .addReply('Ping', 'ping')
  .addUrl('Buka Website', 'https://example.com')
  .addCopy('Salin Kode', 'ELAINA2026')

await message.send(jid)
```

### Button dengan Gambar

```js
const message = new MB.Button(sock)
  .setImage('https://example.com/elaina.jpg')
  .setTitle('Elaina')
  .setBody('Pesan interaktif dengan header gambar.')
  .setFooter('Powered by Elaina Baileys')
  .addReply('Menu', 'menu')
  .addUrl('Website', 'https://example.com')

await message.send(jid)
```

### Daftar Helper Button

```js
.addReply(displayText, id)
.addUrl(displayText, url)
.addCopy(displayText, copyCode)
.addCall(displayText, id)
.addReminder(displayText, id)
.addCancelReminder(displayText, id)
.addAddress(displayText, id)
.addLocation(options)
.addSelection(title, options)
.addButton(name, params)
```

Builder-nya juga menyediakan:

```js
.setTitle(text)
.setSubtitle(text)
.setBody(text)
.setFooter(text)
.setImage(urlOrBuffer)
.setVideo(urlOrBuffer)
.setDocument(urlOrBuffer)
.setMedia(object)
.setContextInfo(object)
.addPayload(object)
.clearButtons()
.setParams(object)
.build(jid)
.send(jid)
```

---

## 📋 Selection / List

Buat list single-select native dengan `addSelection`, `makeSection`, dan `makeRow`.

```js
const list = new MB.Button(sock)
  .setTitle('Elaina Menu')
  .setBody('Pilih satu menu.')
  .setFooter('Elaina Baileys')
  .addSelection('Buka Menu')
  .makeSection('Menu Utama')
  .makeRow('', 'Profil', 'Buka menu profil', 'profile')
  .makeRow('', 'Pengaturan', 'Buka menu pengaturan', 'settings')
  .makeSection('Lainnya')
  .makeRow('', 'Tentang', 'Tentang bot ini', 'about')

await list.send(jid)
```

> [!IMPORTANT]
> `single_select` hanya tergambar di **Android**. WhatsApp Web dan iOS tidak punya kodenya — namanya tidak ada di daftar native-flow mereka, jadi pesannya jatuh ke kartu teks biasa dan list-nya hilang. Ini bukan hal yang bisa ditambal dari library. Lihat [Dukungan Native Flow](#dukungan-native-flow) untuk yang memang tergambar di mana-mana.

### Dukungan Native Flow

WhatsApp Web memegang daftar nama button native-flow yang tetap. Apa pun di luar daftar itu dibuang dan pesannya diturunkan jadi `phone_only_feature` — teksnya tetap sampai, button-nya tidak.

```js
import { MB } from 'shirokocode'

MB.checkNativeFlowButtons([{ name: 'single_select' }])
// { ok: false, unsupported: ['single_select'], problems: ['"single_select" is not a native flow WhatsApp Web or iOS can render, only Android shows it'] }

MB.isWebSupportedButtonName('quick_reply')  // true
```

Tergambar di mana-mana: `quick_reply`, `cta_url`, `cta_call`, `cta_copy`, `cta_catalog`, `catalog_message`, `galaxy_message`, `order_status`, `payment_reminder`, `booking_confirmation`, `payment_request`, `api_signup`, `inapp_signup`, `cta_app`, `form_message`.

Hanya Android: `single_select`, `send_location`, `address_message`, `cta_reminder`, `cta_cancel_reminder`.

Dua batas, dibaca dari klien, bukan dikira-kira:

| Button pertama | Maksimum button |
|---|---|
| `quick_reply` | 10 |
| selain itu | 3 |

Quick reply tidak bisa dicampur dengan jenis button lain dalam satu pesan — klien menolak seluruh kumpulannya, bukan cuma button yang menyimpang.

Kalau kamu butuh satu menu yang jalan di semua platform, pakai sampai 10 button `addReply`, atau kirim pilihannya sebagai teks dan biarkan pengguna menjawab. Tidak ada trik protokol yang membuat list single-select muncul di Web.

---

## 🎛️ ButtonV2

`ButtonV2` menyediakan builder button klasik yang lebih sederhana.

```js
import { MB } from 'shirokocode'

const message = new MB.ButtonV2(sock)
  .setTitle('Elaina')
  .setSubtitle('WhatsApp Bot')
  .setBody('Pilih satu tindakan.')
  .setFooter('Elaina Baileys')
  .setThumbnail('https://example.com/elaina.jpg')
  .addButton('Menu', 'menu')
  .addButton('Ping', 'ping')

await message.send(jid)
```

---

## 🎠 Carousel

Kartu carousel bisa dibuat dari `Button.toCard()` lalu diserahkan ke `Carousel`.

```js
import { MB } from 'shirokocode'

const card1 = await new MB.Button(sock)
  .setImage('https://example.com/card1.jpg')
  .setBody('Kartu pertama')
  .addReply('Pilih', 'card_1')
  .toCard()

const card2 = await new MB.Button(sock)
  .setImage('https://example.com/card2.jpg')
  .setBody('Kartu kedua')
  .addUrl('Buka', 'https://example.com')
  .toCard()

const carousel = new MB.Carousel(sock)
  .setBody('Pilih salah satu kartu di bawah.')
  .setFooter('Elaina Carousel')
  .addCard([card1, card2])

await carousel.send(jid)
```

> [!IMPORTANT]
> Setiap kartu carousel wajib punya lampiran media gambar atau video di header-nya.

---

## 🤖 AIRich

`AIRich` adalah builder respons rich bawaan untuk bermacam layout dan jenis konten.

Ia tidak lewat `sock.sendMessage`, dan memang tidak bisa. `send` merelay pesannya lalu langsung mengirim satu suntingan `protocolMessage` untuk pesan itu sendiri — unified response baru tergambar setelah stanza kedua itu mendarat. Itu dua stanza dari satu panggilan, dan bukan hal yang bisa dikembalikan `sendMessage`; ia memberimu satu `WebMessageInfo` untuk satu pesan. Jadi respons rich dibangun di atas sebuah instance lalu direlay oleh builder-nya sendiri, dan semua contoh di bawah mulai dari `new MB.AIRich(sock)` dan berakhir di `await rich.send(jid)`.

**`import { MB }` adalah satu-satunya impor di bagian ini**, termasuk halaman mini app HTML, A2UI, dan semua pembacanya — `MB.htmlSection(…)`, `MB.sendHtmlApp(…)`, `MB.a2uiText(…)`, `MB.decodeAIRich(…)`, `MB.TaskStatus.RUNNING`. Lihat [Satu impor, seluruh builder](#satu-impor-seluruh-builder). Named export-nya tetap jalan tanpa perubahan kalau kamu lebih suka itu; keduanya fungsi yang sama, bukan salinan.

```js
import { MB } from 'shirokocode'

const rich = new MB.AIRich(sock)
rich.addText('Halo')
await rich.send(jid)
```

`send` menerima opsi yang sama dengan `build` — `quoted`, `messageId`, `forwardWrapper`, `notification` — dan `sendEdit` menggantikan pesan yang sudah tampil di layar. Serahkan jid bot sendiri lewat `botJid` kalau kamu mau atribusi forward-nya menyebut sesuatu selain bawaannya.

Satu panggilan `send` mengirim dua stanza: pesannya, lalu suntingan `protocolMessage` type 14 yang membawa isi yang sama. Yang kedua itu yang membuat kartunya tergambar tanpa unduhan, jadi kalau ia gagal `send` ikut melempar — errornya membawa `relayedKey`, kunci stanza pertama yang sudah terlanjur keluar, supaya kamu bisa mengulang `sendEdit` sendiri. Sebelumnya kegagalan itu ditelan diam-diam dan `send` tetap mengembalikan kunci seolah semuanya beres, padahal yang sampai cuma pesan kosong.

### Teks + Kode + Tabel

```js
import { MB } from 'shirokocode'

const rich = new MB.AIRich(sock)
  .setTitle('Elaina AI')
  .setFooter('Dibuat dengan AIRich')
  .addText('Halo! Ini respons rich.')
  .addCode('javascript', `console.log('Halo Elaina')`)
  .addTable([
    ['Fitur', 'Status'],
    ['Button', 'Tersedia'],
    ['Carousel', 'Tersedia'],
    ['AIRich', 'Eksperimental']
  ])
  .addSuggest(['Lihat menu', 'Bantu aku', 'Tentang Elaina'])

await rich.send(jid)
```

### Kenapa bisa tidak muncul sama sekali

Pesan AI Rich dikirim terbungkus `botForwardedMessage`, persis seperti forward Meta AI yang asli, dan itu bawaannya.

Sempat tidak begitu. `build` dan `send` pernah menaruh `richResponseMessage` di tingkat atas, alasannya di bundle WA Web pembungkusnya cuma dibuka di belakang satu gerbang:

```js
: n && o("WAWebBotBaseGating").isRichResponseForwardReceivingEnabled() ? n : u || null
```

`n` di situ `botForwardedMessage`, gerbangnya AB prop `ai_rich_response_forward_receiving_enabled` (id 16682), dan bawaannya memang **false** — di `WAWebABPropsConfigs` nilainya `[16682,"bool",!1,!0]` dan `getABPropConfigValue` membaca elemen ketiga.

Tapi itu tabel WA **Web**, sedangkan yang membaca pesan-pesan ini ada di ponsel. Di dex Android nama prop itu tidak ada sama sekali; yang ada cuma nama kolom penyimpanan — `ai_rich_response_core_blob`, `ai_rich_response_message_type`, dan seterusnya. Di sana bentuk tanpa pembungkus tidak digambar: relay-nya berhasil, id pesannya kembali, dan yang muncul di layar tidak ada. Jadi bawaannya kembali terbungkus, sama dengan jalur kirim MessageBuilder v4.7 — dua stanza, `botForwardedMessage` di kedua-duanya, `protocolMessage` type 14 yang kedua.

Beri `forwardWrapper: false` ke `build`, `send`, `buildEdit`, atau `forwardRichResponse` kalau kamu memang menargetkan WA Web dan tahu prop itu menyala di sana.

### Kenapa cuma judulnya yang muncul

Bubble-nya tampil, judulnya tampil, tapi badannya kosong. Dari dex Android `2.26.37.1`, pemilih baris percakapan (`LX/Dox;->A00`) punya tiga jalur untuk satu respons rich:

1. **Termasker** — hanya kalau status verifikasi pesannya **FAILED**, di balik prop `ai_rich_response_unknown_sender_verification_masking_enabled` (id 27635). Log klien: `ConversationRowAiUnknownSenderMasked: signature verification failed`.
2. **Pratinjau** — pengirim tak dikenal dengan konten belum disetujui, prop `ai_rich_response_unknown_sender_preview_enabled` (id 27355).
3. **Penuh** — `ConversationRowBotRichResponse`, badan digambar dari `unifiedResponse`.

Kuncinya di klasifikator `LX/ANE;->A00`: ia membaca status verifikasi pesan sebagai satu dari empat enum `LX/9sz;` — `UNKNOWN`, `VALID`, `FAILED`, `DOWNLOAD_CONSENT_ACCEPTED` — dan **default-nya `UNKNOWN`** kalau proof-nya tidak ada. Di seluruh pemilih baris, enum ini cuma pernah dibandingkan dengan satu nilai: **`FAILED`**. Jadi cabang masking hanya kena kalau proof-nya **ada tapi tidak sah**.

Di situlah masalah versi lama: `AIRich` selalu memasang `verificationMetadata` placeholder (byte acak berpenanda), jadi statusnya selalu `FAILED` sehingga selalu termasker di akun yang prop-nya menyala. Tanda tangan sah cuma bisa dibuat Meta (`CN=Meta WA Feature Root CA`, ECDSA P-256), jadi placeholder tidak akan pernah jadi `VALID`.

Perbaikannya: **jangan kirim proof sama sekali.** Tanpa proof, statusnya `UNKNOWN`, bukan `FAILED`, dan cabang masking tidak punya jalur untuk `UNKNOWN`. Itu sekarang bawaan `build`/`send` (`verification: 'auto'`):

| `verification` | verificationMetadata | Status di klien | Efek di prop 27635 |
|---|---|---|---|
| `'auto'` (bawaan) | tidak dikirim (kecuali forward asli) | `UNKNOWN` | **tidak termasker** |
| `'placeholder'` | proof palsu | `FAILED` | termasker |
| forward Meta AI asli | tanda tangan Meta ikut | `VALID` | tampil penuh |

```js
const msg = await rich.send(jid)                          // auto: proof dihilangkan
msg.aiVerification   // 'omitted'     = tanpa proof, status UNKNOWN (bawaan)
                     // 'placeholder' = proof palsu, status FAILED (opt-in)
                     // 'preserved'   = tanda tangan Meta asli, status VALID
```

Sejujurnya soal batasnya: ini **melewati cabang masking (27635)**, dan itu penyebab tersering "cuma judul". Tapi ia **tidak** menembus cabang pratinjau (27355) — kalau akun penerima mengaktifkan gerbang unknown-sender itu, kartunya masih bisa dipangkas, dan tidak ada di payload yang mengubahnya karena itu soal apakah pengirimnya bot Meta terdaftar. `UNKNOWN` tidak pernah lebih buruk dari `FAILED`; di banyak akun ia yang membuat bedanya antara judul-saja dan tampil penuh. Ini disimpulkan dari alur kontrol di dex, bukan diuji di perangkat — jadi uji di akunmu, dan kalau masih terpangkas, dua jalur di bawah yang pasti.

`send()` memperingatkan sekali per proses cuma kalau kamu **sengaja** memilih `verification: 'placeholder'`. `AIRich.isMetaSignature(verificationMetadata)` mengecek keaslian tanda tangan dari sebuah pesan.

Yang **pasti tampil penuh** cuma dua:

| Maksudmu | Pakai |
| --- | --- |
| Kartu kaya yang dijamin muncul ke siapa pun | `Button`, `ButtonV2`, `Carousel` (`interactiveMessage`) — jalur render beda, tidak lewat gerbang ini |
| Meneruskan jawaban Meta AI yang asli | `forwardRichResponse(sock, jid, msg)` — byte dan tanda tangan Meta ikut apa adanya, jadi `aiVerification`-nya `preserved` |

AIRich buatan sendiri tetap berguna untuk mengembangkan/menguji bentuk kartu dan untuk penerima yang prop-nya belum dinyalakan, tapi jangan mengandalkannya tampil penuh ke sembarang akun.

Helper AIRich lain yang tersedia antara lain:

```js
.addText(text)
.addCode(language, code)
.addTable(rows)
.addSource(sources)
.addReels(items)
.addImage(imageUrl, options)
.addVideo(videoUrl, options)
.addProduct(data)
.addPost(data)
.addTip(text)
.addSuggest(suggestion, options)
.addFOAText(text)
.addMetadata(text)
.addWidget(data, options)
.addFooterAction(data, options)
.addSection(section)
.addSubmessage(submessage)
```

### Apa Yang Bisa Dicampur Dengan Apa

Respons rich dan pesan interaktif kelihatannya seharusnya bisa digabung, dan menu bot yang memasangkan `nativeFlowMessage` dengan `bloksWidget` memberi kesan apa pun bisa. Baca kliennya, dan semuanya terbagi rapi jadi satu hal yang tidak bisa dicampur dan dua yang bisa.

#### Kunci konten tingkat atas tidak pernah bisa dicampur

`richResponseMessage` itu field **97** dari `Message`. `interactiveMessage` **45**, `extendedTextMessage` **6**, `conversation` **1**. Protobuf dengan senang hati mengenkode dua di antaranya bersebelahan, dan keduanya selamat dalam perjalanan — tapi setiap resolver memilih tepat satu, mengikuti urutan field, dan sisanya cuma beban mati di wire:

```js
proto.Message.encode({ richResponseMessage, interactiveMessage }).finish()
// kunci di wire   : interactiveMessage, richResponseMessage
// getContentType() : interactiveMessage        ← respons rich-nya diabaikan
```

Jadi tidak ada yang namanya "respons rich dengan button". Kirim dua pesan, atau pilih satu bentuk.

#### Di dalam `interactiveMessage`, tiga slot ikut dan tiga saling berebut

Klien menentukan jenis interaktifnya dengan menelusuri enum-nya sendiri lalu mengambil field pertama yang ada:

```js
InteractiveMessageType = { NATIVE_FLOW: 'nativeFlowMessage', SHOPS_STOREFRONT: 'shopStorefrontMessage', CAROUSEL: 'carouselMessage' }
getInteractiveMessageTypeForProto = f => members().find(t => fieldNameFor(t) in f)
```

Jadi `nativeFlowMessage`, `shopStorefrontMessage`, dan `carouselMessage` **saling berebut** — yang pertama ada yang menang dan menentukan `interactiveType`, apa pun urutan penulisanmu. Dan ketiganya memang `oneof` protobuf sungguhan (field 4, 5, 6, 7), yang dipaksakan runtime protobuf aplikasi saat parse dengan menyimpan hanya yang terakhir di wire: setel dua, Web mengambil field 6 sementara aplikasi mengambil field 7. Jangan pernah menyetel dua.

`header` (1), `body` (2), `footer` (3), `bloksWidget` (8), dan `contextInfo` (15) duduk **di luar** oneof itu, jadi semuanya ikut bersama payload mana pun yang menang. Itu sebabnya memasangkan `nativeFlowMessage` dengan `bloksWidget` itu sehat secara struktur, bukan trik.

Dua detail yang hanya muncul saat parse:

- **Di Web, `carouselMessage` tetap di-parse walau `nativeFlowMessage` yang menang.** Carousel-nya dibaca ke `carouselCardsParsed` secara terpisah, jadi kartu dan button tiba bersamaan di sana — tapi kalau carousel-nya gagal di-parse, seluruh pesannya jatuh ke node tidak didukung, button ikut. Jangan membangun di atas ini: oneof di atas berarti aplikasi tidak pernah melihat kedua paruhnya.
- **Widget A2UI yang valid menunda pemeriksaan nama native-flow.** Pengamannya berbunyi `if (!S && (msgContext === 'relay' || msgContext === 'history'))`, di mana `S` adalah `bloksWidget.type === 'im_a2ui' && isBloksWidgetEnabled()`. Dengan widget itu terpasang dan prop-nya aktif, `isValidNativeFlowName` dan `isValidNativeFlowMessage` dilewati sama sekali.

Keduanya berdiri di belakang satu syarat keras:

```js
isSupportedInteractiveMessageVersion(type, payload) {
  const n = payload?.messageVersion
  if (n == null || type == null) return false
  switch (type) { case NATIVE_FLOW: return n <= 1; case SHOPS_STOREFRONT: return n <= 1; case CAROUSEL: return n <= 1 }
}
```

`messageVersion` **wajib** ada di slot yang menang, dan nilainya harus `1` atau kurang. Hilangkan itu dan pesannya tidak didukung sebelum semua yang di atas dijalankan — tidak ada versi 9. Kunci konten `nativeFlow` menyetelnya untukmu.

#### Constraint tombol, dan kenapa itu menentukan segalanya

`nativeFlowMessage.name` **bukan** yang dibaca klien. Nama flow-nya diturunkan dari button-nya, dan hanya kalau button-nya lolos pemeriksaan:

```js
getBizNativeFlowName = ({ interactiveMessage: m }) => {
  const p = m?.nativeFlowMessage?.buttons
  if (p?.length > 0 && !buttonsViolateButtonImprovementsConstraints(p.map(b => ({ nativeFlowButton: b }))))
      return MB.getNativeFlowNameByButtonName(p[0].name)          // ← satu satunya cabang yang dicapai bot
  if (e.buttonsMessage?.buttons?.length === 1) return …          // buttonsMessage lama
  const f = !(p?.length) && (body.text || header.title || footer.text || header.imageMessage) && !m?.shopStorefrontMessage
  if (f) return MIXED                                            // ← hanya kalau TIDAK ADA button
  // selain itu: undefined
}
```

Perhatikan arti `MIXED` yang sebenarnya di situ: itu nama untuk pesan interaktif **tanpa button sama sekali**. Bukan "campuran jenis button", dan `name: 'mixed'` di protobuf tidak pernah dilihat.

Ini pemeriksaannya, lengkap:

```js
const QUICK_REPLY_LIMIT = 10, OTHER_LIMIT = 3
const SUPPORTED = [QUICK_REPLY, CTA_CALL, CTA_URL, CTA_CATALOG, CATALOG_MESSAGE, CTA_COPY_CODE, CTA_FLOW,
                   ORDER_STATUS, PAYMENT_REMINDER, BOOKING_CONFIRMATION, PAYMENT_REQUEST,
                   API_SIGNUP, INAPP_SIGNUP, CTA_APP, FORM_MESSAGE]

const isQuickReply = b => b.nativeFlowButton?.name === String(QUICK_REPLY)

buttonsViolateButtonImprovementsConstraints = e => {
  if (e.length === 0) return false
  const firstIsQR = isQuickReply(e[0])
  if (e.length > (firstIsQR ? QUICK_REPLY_LIMIT : OTHER_LIMIT)) return true
  return !e.slice(1).every(b => {
    const mapped = MB.getNativeFlowNameByButtonName(b.nativeFlowButton?.name)
    return (mapped != null ? SUPPORTED.includes(mapped) : true) && firstIsQR === isQuickReply(b)
  })
}
```

Tiga aturan keluar dari situ:

1. **Setiap button harus sejenis dengan button pertama** — quick reply atau bukan. Satu `cta_url` di sebelah `quick_reply` merusak seluruh daftarnya.
2. **Maksimum 10 button kalau yang pertama `quick_reply`, maksimum 3 kalau bukan.**
3. Button berikutnya yang namanya terpetakan ke flow yang dikenal harus salah satu dari lima belas di atas. Nama yang tidak dikenali lolos aturan yang satu ini.

**Semua itu khusus WA Web.** `buttonsViolateButtonImprovementsConstraints` dan `isValidNativeFlowName` tidak muncul di mana pun di APK Android — tidak di dex mana pun. Aplikasi mengambil keputusan tidak-didukungnya sendiri di `FMessageInteractiveFactory/isUnknownInteractiveMessage`, dan predikat di sekitarnya (`interactiveMessageCase_`, plus satu tes `buttons.size() == 1` yang hanya dipakai untuk alur pembayaran) melihat kasus oneof-nya dan nama button pertamanya. Tidak ada batas jumlah dan tidak ada aturan sejenis. Jadi pesan yang membawa `cta_url`, `cta_call`, `send_location`, `quick_reply`, dan `single_select` sekaligus memang tergambar di ponsel — dan di situ pula satu-satunya tempat beberapa nama itu ada, sesuai [Dukungan Native Flow](#dukungan-native-flow).

Langgar satu aturannya dan nama flow-nya kembali `undefined`, dan di Web itu fatal satu langkah kemudian:

```js
isValidNativeFlowName = ({ bizInfo, msgContext, name }) => {
  if (msgContext !== 'relay' && name != null) return true
  const a = bizInfo?.nativeFlowName
  if (a == null || name == null) return false            // ← nama undefined, sebelum apa pun yang lain
  return cast(a) === MIXED || … ? true : cast(a) === name
}
```

Pesan masuk itu relay, jadi `name == null` mengembalikan false dan pesannya jadi node tidak didukung di Web — button, teks, footer, semuanya, sementara pesan yang sama tergambar normal di ponsel. Perhatikan urutannya: pintu darurat `MIXED` diperiksa **setelah** tes null, jadi node `<biz>` yang mengaku `mixed` juga tidak menyelamatkan daftar button yang melanggar.

Node `<biz>` itu paruh yang lain, dan library ini sudah mengirimnya. Kalau button pertamanya bukan salah satu dari sedikit flow yang butuh namanya sendiri, yang dikirim adalah:

```xml
<biz actual_actors="2" host_storage="2" privacy_mode_ts="…">
  <interactive type="native_flow" v="1">
    <native_flow v="9" name="mixed"/>
  </interactive>
  <quality_control decision_id="…" source_type="third_party">…</quality_control>
</biz>
```

`v="9" name="mixed"` itu atribut stanza, tidak berhubungan dengan `messageVersion` di protobuf — yang tetap harus `1`. Dengan node-nya menyebut `mixed`, nama flow apa pun yang dihasilkan button-mu diterima, jadi constraint button di atas satu-satunya yang masih bisa gagal.

`nativeFlowButtonsViolateConstraints` diekspor supaya kamu bisa memeriksa sendiri satu daftar terhadap aturan Web, dan menyerahkan daftar yang melanggar akan mencatat peringatan yang menyebutkan batasnya dan jenis yang ditemukannya. Itu peringatan dan bukan error justru karena aplikasi tetap menggambarnya: anggap sebagai "ini akan kosong bagi siapa pun yang membaca di desktop", bukan "ini rusak".

Ini campuran lengkapnya lewat `sendMessage`, tanpa impor — satu jenis button, masih di dalam batasnya, jadi tergambar di mana-mana:

```js
const teks = '✨ MENU ELAINA\n\nPilih kategori di bawah.'

await sock.sendMessage(jid, {
  text: teks,
  footer: 'Elaina - MultiDevice',
  nativeFlow: [
    { text: 'Semua Menu', id: '.allmenu' },
    { text: 'Downloader', id: '.menu downloader' },
    { text: 'Sticker', id: '.menu sticker' }
  ],
  optionText: 'Pilih Kategori',
  optionTitle: 'Kategori',
  bloksWidget: {
    type: 'im_a2ui',
    uuid: crypto.randomUUID(),
    fallback: teks,
    data: JSON.stringify({ type: 'info_card', title: '✨ MENU ELAINA', body: 'Pilih kategori di bawah.' })
  }
})
```

Mencampur jenis dalam satu pesan tidak masalah bagi pembaca di ponsel, dan bentuknya seperti ini — lima jenis, lima nama, empat di antaranya memang tidak punya nama flow di WA Web:

```js
await sock.sendMessage(jid, {
  text: 'Semua jenis tombol dalam satu pesan',
  footer: 'Elaina - MultiDevice',
  nativeFlow: [
    { text: 'Balas', id: '.menu' },
    { text: 'Situs', url: 'https://nixel.dev' },
    { text: 'Telepon', call: '+628000000000' },
    { name: 'send_location', buttonParamsJson: '' },
    { text: 'Pilih', sections: [{ title: 'Kategori', rows: [{ title: 'Downloader', id: '.menu downloader' }] }] }
  ]
})
```

Itu mencatat peringatan constraint-nya dan tergambar di ponsel. Kalau pesan yang sama juga harus jalan di tab browser, pecah supaya setiap pesan membawa satu jenis saja, maksimum tiga untuk jenis non-quick-reply:

```js
await sock.sendMessage(jid, {
  text: 'Tautan penting',
  nativeFlow: [
    { text: 'Situs', url: 'https://nixel.dev' },
    { text: 'Channel', url: 'https://whatsapp.com/channel/xxxx' }
  ]
})
```

Ada satu jalan keluar dari seluruh pemeriksaan ini, dan itu alasan kenapa menu dengan kartu A2UI bisa lebih longgar daripada yang tanpa: `if (!S && (msgContext === 'relay' || …))`. Dengan widget `im_a2ui` yang valid dan `im_bloks_widget_enable` aktif, validasi nama flow-nya tidak pernah dijalankan. Itu gerbang yang tidak kamu kendalikan, jadi bangun button-nya tetap sesuai aturan dan anggap widget-nya bonus.

Jaga `bloksWidget.fallback` identik byte-per-byte dengan `text`. Klien menyembunyikan teks bubble-nya hanya kalau widget-nya aktif **dan** keduanya sama (`if (S && k === msg.bloksWidget?.fallback) k = null`), jadi payload yang sama menggambar widget-nya di tempat prop-nya aktif dan teks biasa di tempat yang tidak, bukan menampilkan isinya dua kali.

#### Di dalam `richResponseMessage`, semuanya bisa dicampur

Di sinilah respons rich benar-benar bisa disusun. Empat daftar berjalan bersama dan tidak ada yang saling berebut:

| Slot | Membawa |
|---|---|
| `sections` | view model-nya — satu per `addText`, `addCode`, `addSection`, … |
| `submessages` | paruh protobuf yang dipasangkan `addTable`, `addCode`, dan `addMap` dengan section-nya |
| `footer_sections` | `addFooterSection`, digambar di bawah badan pesan |
| `embedded_screens` | `addEmbeddedScreen`; WhatsApp memanggil `stripEmbeddedScreens` sebelum menggambar, jadi ini sampai ke model tapi tidak menggambar apa-apa |

`messageContextInfo` ikut di sebelahnya di tingkat atas, bukan berebut, karena pemindaian kunci kontennya hanya mencocokkan `conversation` atau nama yang mengandung `Message` — dan `messageContextInfo` tidak mengandung keduanya. Begitulah `botMetadata` dan bukti verifikasinya bisa ikut bersama respons rich.

Widget Bloks juga bisa hidup **di dalam** respons rich, bukan di sebelahnya, sebagai section ketimbang field `interactiveMessage`:

```js
import { MB } from 'shirokocode'

const rich = new MB.AIRich(sock).setTitle('Elaina AI')

rich.addText('*Statistik hari ini*')
rich.addSection(MB.bloksSection('im_a2ui', { type: 'info_card', title: 'Penjualan', body: 'Rp 1.250.000' }))

await rich.send(jid)
```

Itu memancarkan `FOABloksPrimitive`, salah satu dari delapan belas nama yang juga digambar WA Web — jadi berbeda dari jalur `interactiveMessage.bloksWidget`, yang ini tidak berada di belakang `im_bloks_widget_enable`.

### Inline Entity di Dalam Teks

`addText` dan `addTable` memindai string-nya untuk empat bentuk mirip markdown lalu mengubahnya menjadi **inline entity** — bagian yang digambar klien sebagai tautan, kutipan, dan rumus di dalam satu paragraf, bukan sebagai section terpisah.

| Kamu menulis | Menjadi | `__typename` |
| --- | --- | --- |
| `[label](https://x.test)` | tautan yang bisa diketuk | `GenAIInlineLinkItem` |
| `[label](!https://x.test)` | sama, tapi ditandai tidak dipercaya | `GenAIInlineLinkItem` |
| `[label](>whatsapp://settings)` | deeplink ke sebuah aplikasi | `GenAIDeeplinkItem` |
| `[](https://x.test)` | kutipan sumber bernomor | `GenAISearchCitationItem` |
| `[x^2]<https://img.test>` | rumus yang digambar | `GenAILatexItem` |

```js
import { MB } from 'shirokocode'

const rich = new MB.AIRich(sock).setTitle('Elaina AI')

rich.addText('buka [Setelan](>whatsapp://settings), atau lihat [situsnya](https://nixel.dev)')

await rich.send(jid)
```

Dua prefiks itu penanda pada **targetnya**, bukan pada labelnya, dan dilepas sebelum dikirim:

- `!` — tautannya tidak dipercaya, jadi `is_trusted: false` ikut dikirim.
- `>` — ini deeplink, jadi dikirim sebagai `deeplink_url` pada `GenAIDeeplinkItem`, bukan `url` pada `GenAIInlineLinkItem`.

Deeplink itu untuk skema yang diserahkan ponsel ke sebuah aplikasi (`whatsapp://`, `fb://`, `instagram://`), bukan ke halaman web. Klien mem-parse keduanya menjadi jenis node yang berbeda, jadi mengirim skema aplikasi sebagai tautan biasa bukan hal yang sama.

```js
rich.addText(text, { deeplink: false })
rich.addText(text, { hyperlink: false, citation: false, latex: false })
rich.addText(text, { extract: false })
```

Tiga baris itu opsi pada satu panggilan, bukan urutan untuk dijalankan apa adanya — pilih flag yang kamu mau lalu kirim seperti di atas.

`AI_RICH_INLINE_ENTITIES` mendaftar keempatnya. Daftarnya sengaja tertutup — parser Web memilih jalur berdasarkan `__typename` dan **melempar** `inline entity <name