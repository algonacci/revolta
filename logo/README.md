# Logo REVOLTA

Aset logo vektor murni (SVG) final untuk **REVOLTA** (*Managed IT Services*, unit **Algo Network Indonesia** — PT Algonacci Sobat Nusantara), disusun mengikuti standar katalog aset produksi grup.

![Pratinjau sistem logo REVOLTA](preview.png)

## Pilih logo (`svg/`)

| Latar atau ruang | Pakai | File |
| --- | --- | --- |
| Gelap (`#0A0A0F`, `#111622`) | Primary (Crisp Silver, Muted Steel, Electric Cyan) | `horizontal-primary`, `stacked-primary`, `icon-primary` |
| Terang (putih, proposal, surat, SOP) | Primary Light (Slate Ink, Slate Steel, Cyan / Deep Cyan) | `horizontal-primary-light`, `stacked-primary-light`, `icon-primary-light` |
| Avatar / kotak siap pakai berlatar | Primary di atas Midnight Obsidian (`#0A0A0F`) | `horizontal-primary-on-dark`, `stacked-primary-on-dark`, `icon-primary-on-dark` |
| Monokrom di latar terang / cetak | Hitam (`#0A0A0F`) | `horizontal-black`, `stacked-black`, `icon-black`, `wordmark-black` |
| Monokrom di latar gelap / Deep Slate | Putih (`#FFFFFF`) | `horizontal-white`, `stacked-white`, `icon-white`, `wordmark-white` |
| Teks saja | Wordmark `REVOLTA` | `wordmark-primary`, `wordmark-black`, `wordmark-white` |

Gunakan `horizontal` untuk navbar, header website (`revolta.id`), dan kop dokumen; `stacked` untuk ruang hero/persegi dan avatar; `icon` untuk favicon/avatar (minimum `24px`); dan jaga clear space minimal setinggi huruf `R` pada `REVOLTA` (minimum `120px` lebar untuk lockup penuh).

## Warna

Selaras dengan identitas visual website [`revolta.id`](https://revolta.id):

| Peran | Nama | Hex |
| --- | --- | --- |
| Primary Background | Midnight Obsidian | `#0A0A0F` |
| Secondary Surface | Deep Slate | `#111622` |
| Primary Foreground (Dark BG) | Crisp Silver | `#F1F5F9` |
| Secondary Coupler (Dark BG) | Muted Steel | `#94A3B8` |
| Primary Foreground (Light BG) | Slate Ink | `#0F172A` |
| Secondary Coupler (Light BG) | Slate Steel | `#475569` |
| Accent Fiber Rail (Dark / Light BG) | Electric Cyan / Vivid Cyan | `#22D3EE` / `#06B6D4` |
| Accent Core Lock (Dark / Light BG) | Cyan Highlight / Deep Cyan | `#67E8F9` / `#0E7490` |
| Monochrome Light | Pure White | `#FFFFFF` |

## Makna logomark (*Optic Coupler V2 — Stepped Coupler Lock*)

Dua kanal arsitektural chamfered atas dan bawah (Crisp Silver dan Muted Steel) menyempit secara presisi mengapit satu rel serat aktif Electric Cyan dengan kunci inti bertingkat (*stepped coupler lock*) di pusatnya — melambangkan jaringan bisnis, failover multi-ISP, server & cloud, monitoring proaktif, backup, dan CCTV yang tersatukan dalam satu pusat kontrol yang rapi, terdokumentasi, dan andal.

## Detail teknis

- Semua huruf `REVOLTA` di-outline penuh ke `<path>` murni dari **Space Grotesk** (interpolasi weight `650`, tracking `+0.115em` dengan *optical kerning* khusus pasangan `EV`, `VO`, `LT`, `TA`) sehingga tampil identik di semua perangkat tanpa ketergantungan font.
- Flat pure-vector `<path>` tanpa `<defs>`, tanpa `transform`, tanpa gradient/glow; seluruh varian monokrom (`*-black` dan `*-white`) menyatukan rel serat dan kunci inti bertingkat menjadi satu `<path>` tunggal tanpa overlap.

## Ekspor PNG (`png/`)

Seluruh 18 varian di `svg/` juga tersedia dalam format PNG resolusi tinggi di `png/` (nama file identik, transparan kecuali varian `*-on-dark.png` yang berlatar penuh `#0A0A0F`):

| Varian | Ukuran PNG | Skala dari `viewBox` |
| --- | --- | --- |
| `horizontal-*.png` (5 file) | `1639 × 448 px` | `4×` |
| `stacked-*.png` (5 file) | `500 × 500 px` | `1:1` (`contain`, berpusat) |
| `wordmark-*.png` (3 file) | `1255 × 320 px` | `4×` |
| `icon-*.png` (5 file) | `1024 × 1024 px` | `8×` |
