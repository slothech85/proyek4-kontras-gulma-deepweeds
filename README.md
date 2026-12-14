# Paket Proyek Akhir Visi Komputer - Proyek 4 (Kelompok NOBO)
Pengaruh Peningkatan Kontras terhadap Klasifikasi Gulma menggunakan CNN (DeepWeeds)

## Isi paket dan kesesuaian dengan panduan (bagian 5, Luaran)
| Luaran yang diminta | Berkas |
|---|---|
| Notebook yang dapat dijalankan ulang (tidak diubah) | Proyek4 Kontras Gulma DeepWeeds.ipynb |
| Laporan teknis (7 bagian sesuai sistematika) | Laporan_Teknis_Proyek4_NOBO.docx |
| Slide presentasi | Presentasi_Proyek4_NOBO.pptx |
| Luaran khusus proyek 4: histogram sebelum/sesudah, citra hasil transformasi, tabel metrik, contoh kesalahan | Luaran_Notebook/ |
| Daftar sumber data | Laporan bagian 7.2 dan di bawah |
| Kontribusi setiap anggota | Laporan bagian 7.3 dan slide 16 |

## Sumber data
DeepWeeds (Olsen dkk., 2019, Scientific Reports 9:2058), lisensi CC BY 4.0.
- labels.csv: https://github.com/AlexOlsen/DeepWeeds/blob/master/labels/labels.csv
- gambar (images.zip, ±492 MB): https://drive.google.com/uc?id=1xnK3B6K6KekDI55vwJ0vnc2IGoDga9cj (tautan resmi dari README repo DeepWeeds, diunduh otomatis oleh notebook)

## Catatan
- Gambar dan angka di laporan dan slide diambil dari output notebook yang sudah dijalankan (seed 42).
- daftar_split.csv direkonstruksi dari labels.csv resmi dengan kode dan seed yang sama seperti notebook (cek ulang dengan daftar_split.csv hasil run Colab kalian). tabel_metrik.csv dan catatan_reproduksibilitas.json di sini direkonstruksi dari output notebook yang sama.
- Sel multi-seed (bagian 8 notebook) belum dijalankan (JALANKAN_MULTI_SEED = False).
