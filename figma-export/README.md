# Aset Desain Figma StockMate

Direktori ini menyimpan aset SVG hasil ekspor desain Figma untuk membantu pemeriksaan visual, implementasi antarmuka, dan proses serah terima desain.

**Dokumen acuan produk:** [PRD MyStockMate.md](../../PRD%20MyStockMate.md).

**Berkas desain sumber:** [Figma StockMate](https://www.figma.com/design/H1tZg4D5ylhHbzq4TSqqg5/StockMate?node-id=0-1).

## Peran PRD dan Figma

- **PRD MyStockMate.md** menjadi acuan utama kebutuhan produk, ruang lingkup fitur, prioritas, teknologi, arsitektur, dan tahapan pengembangan.
- **Figma** menjadi acuan visual UI/UX, termasuk design system, komponen, tata letak layar, tema, dan interaksi yang dirancang.
- **Aset SVG di direktori ini** merupakan hasil ekspor untuk referensi dan implementasi; aset ini bukan pengganti dokumen PRD maupun berkas desain Figma sumber.

Keberadaan suatu layar di Figma tidak otomatis berarti fiturnya termasuk MVP, sudah diprioritaskan, atau telah selesai diimplementasikan. Sebelum mengembangkan layar atau fitur, cocokkan dengan ruang lingkup dan roadmap pada PRD. Jika terdapat ketidaksesuaian, jangan mengubah kebutuhan produk hanya berdasarkan gambar; catat perbedaannya dan ikuti keputusan produk yang terdokumentasi.

## Struktur direktori

```text
docs/figma-export/
├── README.md
└── assets/
    ├── foundations/
    │   ├── StockMate Color Tokens.svg
    │   ├── StockMate Typography.svg
    │   ├── StockMate Layout Scale.svg
    │   ├── StockMate Component Library.svg
    │   └── StockMate Handoff.svg
    └── screens/
        ├── light/
        │   └── 29 berkas SVG layar tema terang
        └── dark/
            └── 28 berkas SVG layar tema gelap
```

## Isi aset

| Kelompok | Jumlah | Lokasi |
| --- | ---: | --- |
| Design foundations | 5 SVG | [assets/foundations](./assets/foundations/) |
| Layar tema terang | 29 SVG | [assets/screens/light](./assets/screens/light/) |
| Layar tema gelap | 28 SVG | [assets/screens/dark](./assets/screens/dark/) |
| **Total** | **62 SVG** | `assets/` |

Kelompok foundations mencakup token warna, tipografi, skala tata letak, pustaka komponen, dan handoff desain. Kelompok screens berisi rancangan layar aplikasi dalam tema terang dan gelap.

## Pedoman implementasi

1. Baca PRD sebelum memulai implementasi.
2. Gunakan Figma dan SVG sebagai referensi visual; jangan menebak ulang spesifikasi yang sudah tersedia.
3. Terapkan design tokens secara konsisten, bukan menyalin nilai warna atau jarak secara acak ke setiap komponen.
4. Pastikan tampilan mendukung Light Theme dan Dark Theme sesuai kebutuhan PRD.
5. Pertahankan pendekatan Mobile First dan implementasi frontend HTML, CSS, serta Vanilla JavaScript (native ES Modules) sesuai PRD.
6. Implementasikan fitur berdasarkan prioritas dan kriteria penerimaan pada roadmap, bukan semata-mata berdasarkan urutan berkas SVG.
7. Jika desain dan PRD tampak tidak selaras, dokumentasikan temuan dan minta keputusan sebelum membuat perubahan ruang lingkup.

## Catatan

Aset di sini adalah ekspor desain untuk referensi pengembangan. Perubahan pada desain sumber sebaiknya diselaraskan dengan aset ekspor dan dokumentasi implementasi agar tidak terjadi perbedaan antara desain, PRD, dan aplikasi.
