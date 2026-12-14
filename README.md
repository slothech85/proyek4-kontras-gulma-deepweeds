# Paket Proyek Akhir Visi Komputer - Proyek 4 (Kelompok NOBO)
Pengaruh Peningkatan Kontras terhadap Klasifikasi Gulma menggunakan CNN (DeepWeeds)

## Isi paket dan kesesuaian dengan panduan (bagian 5, Luaran)
| Luaran yang diminta | Berkas |
|---|---|
| Notebook yang dapat dijalankan ulang | Proyek4 Kontras Gulma DeepWeeds.ipynb |
| Laporan teknis (7 bagian sesuai sistematika) | Laporan_Teknis_Proyek4_NOBO.docx |
| Slide presentasi | Presentasi_Proyek4_NOBO.pptx |
| Luaran khusus proyek 4: histogram sebelum/sesudah, citra hasil transformasi, tabel metrik, contoh kesalahan | Output Notebook/ |
| Daftar sumber data | Laporan bagian 7.2 dan di bawah |
| Kontribusi setiap anggota | Laporan bagian 7.3 dan slide 16 |
| Proposal kelompok | Proposal proyek 4 kelompok 5 viskom.docx |

## Sumber data
DeepWeeds (Olsen dkk., 2019, Scientific Reports 9:2058), lisensi CC BY 4.0.
- versi data: repo https://github.com/AlexOlsen/DeepWeeds pada commit da084f62bcd1a2b0afeb8b81f1a27be3186391a1 (5 Oktober 2020)
- labels.csv: https://github.com/AlexOlsen/DeepWeeds/blob/master/labels/labels.csv
- gambar (images.zip, ±492 MB): https://drive.google.com/uc?id=1xnK3B6K6KekDI55vwJ0vnc2IGoDga9cj (tautan resmi dari README repo DeepWeeds, diunduh otomatis oleh notebook)

## Catatan
- Gambar dan angka di laporan dan slide diambil dari output notebook yang sudah dijalankan (seed 42).
- Gambar di Output Notebook/ diambil dari output notebook hasil run Colab (isinya sama, resolusinya lebih rendah daripada file 150 dpi yang disimpan notebook). tabel_metrik.csv dan catatan_reproduksibilitas.json disalin dari output notebook yang sama. daftar_split.csv dibuat ulang dari labels.csv dengan kode dan seed yang sama seperti notebook.
- Sel multi-seed (bagian 8 notebook) belum dijalankan (JALANKAN_MULTI_SEED = False).
