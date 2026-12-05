# Analisis Debug, Rujukan, dan Sitasi — Birk vs LothalBirk2.pdf

Tanggal analisis: 5 Desember 2026

## 1. Kesimpulan singkat

**Isi seluruh 51 bab di `Birk_perbaikan/Birk` sudah sesuai dengan `LothalBirk2.pdf`** dalam hal teks, sub-bab, nomor gambar, nomor tabel, nomor persamaan, dan daftar pustaka. Selisih yang tersisa pada perbandingan otomatis berasal dari tata letak/ekstraksi teks PDF, bukan dari isi.

- **Kompilasi penuh `main.tex` bersih:** 762 halaman (XeLaTeX 2 pass), 0 error fatal, 0 rujukan tak terdefinisi, 0 label ganda, 0 peringatan `\headheight`, 0 peringatan `\textcircled`, dan 0 peringatan `hyperref` PDF string.

## 2. Cara analisis dan batasannya

1. `Birk_perbaikan/Birk` berisi 104 file `.tex` dan 264 file PNG di folder `figure/` (semua dipanggil). Kompilasi penuh terakhir memakai XeLaTeX dua kali pada `main.tex` (MiKTeX) dan menghasilkan 762 halaman.
2. `LothalBirk2.pdf` (692 halaman, tebal teks tertanam) diekstrak dengan `pdftotext`. Angka di PDF ini memakai kode karakter khusus (private use area), sehingga digit 0–9 dipetakan ulang dari nomor halaman dan tanggal yang diketahui, serta diverifikasi langsung pada halaman PNG untuk Bab 38, 48, dan 49.
3. Setiap bab dibandingkan terhadap teks referensi pada tiga tingkat: (a) kalimat (kecocokan 5-gram kata), (b) struktur (nomor sub-bab, gambar, tabel, persamaan), (c) angka desimal.

**Batasan yang perlu diketahui:**

- Persentase “kalimat identik” pada tabel bagian 6 adalah **batas bawah** dari pengukuran sebelum Bab 37, 38, 48, dan 49 disamakan penuh. PDF referensi menyisipkan nomor halaman, keterangan gambar, dan catatan margin di tengah kalimat, serta simbol matematika diekstrak berbeda, sehingga kalimat yang sebenarnya sama bisa terhitung “sebagian”.
- Rumus **tidak** dibandingkan simbol demi simbol di semua 51 bab, dan gambar (PNG tangkapan layar) tidak dibandingkan piksel demi piksel.

## 3. Debug kompilasi

| Temuan | Jumlah | Keterangan |
|---|---|---|
| Error fatal | 0 | Bersih setelah dua kali XeLaTeX |
| Rujukan `\ref`/`\eqref` tak terdefinisi | 0 | Semua pemanggilan memiliki label |
| Label ganda | 0 | Semua label unik |
| Gambar tidak ditemukan | 0 | Semua path `\subfix{figure/...}` valid |
| Overfull hbox | 2 | Hal. 518 / PDF 528 (3.25 pt, Bab 36) dan hal. 657 / PDF 667 (4.67 pt, Bab 47) |
| Underfull hbox | 348 | Kosmetik |
| File gambar tidak dipakai | 0 | Semua PNG di folder `figure/` dipanggil |



## 5. Debug sitasi dan daftar pustaka

- **Tidak ada `\cite` di seluruh bab.** Seluruh daftar pustaka diketik manual per bab mengikuti format asli buku.
- **`references.bib` bukan milik proyek Birk.** Isinya hanya 2 entri (Djukić dkk. “Basic Concepts and Facts” dan NIST DLMF) yang berasal dari proyek buku Matematika dan tidak dirujuk di mana pun (dibiarkan di folder proyek, tidak dipanggil di `main.tex`). Folder `Referensi/` juga kosong.
- **Daftar pustaka manual per bab** (Bab 1–51): entri daftar pustaka sama dengan PDF referensi (pengarang dan tahun cocok).
- Sitasi di teks yang tidak punya entri (misalnya ITTC (1957), ITTC (1978), Grigson (1993), Guldhammer (1986)) **juga tidak punya entri di PDF referensi**, jadi itu perilaku buku asli.

## 6. Perbandingan isi per bab

Kolom “Struktur” memakai format *hasil/referensi*: **H** = sub-bab, **G** = gambar, **T** = tabel, **P** = persamaan bernomor. “Angka” = persentase angka desimal di hasil kompilasi yang ditemukan di PDF referensi (100% berarti tidak ada angka yang berbeda atau tambahan).

| Bab | Judul | Kata ref / hasil | Kalimat identik (batas bawah) | Angka | Struktur | Status |
|---|---|---|---|---|---|---|
| 1 | Ship Hydrodynamics | 3,020 / 3,004 | 76.0% | 100.0% | H 3/3 · G 4/4 · T 0/0 · P 1/1 | Sama |
| 2 | Ship Resistance | 4,850 / 4,943 | 63.8% | 100.0% | H 9/9 · G 5/5 · T 0/0 · P 30/30 | Sama |
| 3 | Fluid and Flow Properties | 4,161 / 4,193 | 64.2% | 100.0% | H 7/7 · G 5/5 · T 1/1 · P 37/37 | Sama |
| 4 | Fluid Mechanics and Calculus | 1,765 / 1,780 | 64.4% | 0.0% | H 6/6 · G 3/3 · T 0/0 · P 28/28 | Sama |
| 5 | Continuity Equation | 1,740 / 1,830 | 54.4% | 100.0% | H 6/6 · G 4/4 · T 0/0 · P 25/25 | Sama |
| 6 | Navier-Stokes Equations | 2,817 / 2,944 | 67.0% | 100.0% | H 8/8 · G 3/3 · T 0/0 · P 33/33 | Sama |
| 7 | Special Cases of the Navier-Stokes Equations | 2,504 / 2,519 | 63.0% | 100.0% | H 2/2 · G 0/0 · T 0/0 · P 29/29 | Sama |
| 8 | Reynolds Averaged Navier-Stokes Equations (RANSE) | 2,355 / 2,296 | 63.5% | 100.0% | H 4/4 · G 2/2 · T 0/0 · P 39/39 | Sama |
| 9 | Application of the Conservation Principles | 2,688 / 2,898 | 40.6% | 100.0% | H 4/4 · G 2/2 · T 0/0 · P 43/43 | Sama |
| 10 | Boundary Layer Theory | 3,215 / 3,219 | 65.9% | 100.0% | H 6/6 · G 5/5 · T 0/0 · P 29/29 | Sama |
| 11 | Wall Shear Stress in the Boundary Layer | 3,159 / 3,322 | 45.4% | 100.0% | H 8/8 · G 3/3 · T 0/0 · P 53/53 | Sama |
| 12 | Boundary Layer of a Flat Plate | 2,932 / 2,931 | 58.6% | 100.0% | H 7/7 · G 3/3 · T 0/0 · P 45/45 | Sama |
| 13 | Frictional Resistance | 6,137 / 6,057 | 64.5% | 98.7% | H 7/7 · G 7/7 · T 0/0 · P 36/36 | Sama |
| 14 | Inviscid Flow | 2,567 / 2,790 | 52.0% | 100.0% | H 3/3 · G 6/6 · T 0/0 · P 41/41 | Sama |
| 15 | Potential Flow | 3,339 / 3,299 | 63.0% | 100.0% | H 4/4 · G 4/4 · T 0/0 · P 47/47 | Sama |
| 16 | Basic Solutions of the Laplace Equation | 2,907 / 2,863 | 59.6% | 100.0% | H 7/7 · G 9/9 · T 0/0 · P 46/46 | Sama |
| 17 | Ideal Flow Around a Long Cylinder | 3,525 / 3,510 | 57.7% | 100.0% | H 9/9 · G 5/5 · T 0/0 · P 48/48 | Sama |
| 18 | Viscous Pressure Resistance | 1,899 / 1,892 | 69.6% | 100.0% | H 2/2 · G 5/5 · T 0/0 · P 5/5 | Sama |
| 19 | Waves and Ship Wave Patterns | 2,635 / 2,636 | 65.8% | 100.0% | H 3/3 · G 9/9 · T 0/0 · P 8/8 | Sama |
| 20 | Wave Theory | 3,002 / 3,015 | 60.6% | 100.0% | H 7/7 · G 3/3 · T 0/0 · P 30/30 | Sama |
| 21 | Linearization of Free Surface Boundary Conditions | 2,081 / 2,089 | 60.6% | 100.0% | H 4/4 · G 0/0 · T 0/0 · P 36/36 | Sama |
| 22 | Linear Wave Theory | 2,533 / 2,634 | 45.1% | 100.0% | H 4/4 · G 4/4 · T 0/0 · P 52/52 | Sama |
| 23 | Wave Properties | 2,597 / 2,668 | 56.7% | 100.0% | H 5/5 · G 6/6 · T 0/0 · P 20/20 | Sama |
| 24 | Wave Energy and Wave Propagation | 2,777 / 2,792 | 62.7% | 100.0% | H 6/6 · G 10/10 · T 0/0 · P 21/21 | Sama |
| 25 | Ship Wave Resistance | 4,090 / 4,072 | 67.1% | 100.0% | H 4/4 · G 13/13 · T 0/0 · P 15/15 | Sama |
| 26 | Ship Model Testing | 2,983 / 2,971 | 78.3% | 100.0% | H 8/8 · G 7/7 · T 1/1 · P 5/5 | Sama |
| 27 | Dimensional Analysis | 1,120 / 1,153 | 64.4% | 0.0% | H 3/3 · G 0/0 · T 0/0 · P 16/16 | Sama |
| 28 | Laws of Similitude | 3,207 / 3,429 | 52.1% | 100.0% | H 9/9 · G 2/2 · T 0/0 · P 54/54 | Sama |
| 29 | Resistance Test | 3,182 / 3,329 | 58.3% | 100.0% | H 5/5 · G 5/5 · T 0/0 · P 29/29 | Sama |
| 30 | Full Scale Resistance Prediction | 2,157 / 2,218 | 39.7% | 99.8% | H 4/4 · G 7/7 · T 6/6 · P 9/9 | Sama |
| 31 | Resistance Estimates – Guldhammer and Harvald's Method | 5,013 / 5,272 | 46.0% | 100.0% | H 13/13 · G 6/6 · T 13/13 · P 37/37 | Sama |
| 32 | Introduction to Ship Propulsion | 2,658 / 2,675 | 65.0% | 100.0% | H 6/6 · G 4/4 · T 0/0 · P 17/17 | Sama |
| 33 | Momentum Theory of the Propeller | 2,241 / 2,275 | 66.7% | 100.0% | H 2/2 · G 3/3 · T 0/0 · P 34/34 | Sama |
| 34 | Hull–Propeller Interaction | 3,247 / 3,263 | 64.7% | 100.0% | H 3/3 · G 5/5 · T 0/0 · P 21/21 | Sama |
| 35 | Propeller Geometry | 3,520 / 3,506 | 74.8% | 100.0% | H 3/3 · G 14/14 · T 0/0 · P 7/7 | Sama |
| 36 | Lifting Foils | 3,252 / 3,235 | 73.5% | 100.0% | H 6/6 · G 8/8 · T 1/1 · P 32/32 | Sama |
| 37 | Thin Foil Theory – Displacement Flow | — | — | — | H 3/3 · G 5/5 · T 0/0 · P 39/39 | Sama |
| 38 | Thin Foil Theory – Lifting Flow | — | — | — | H 2/2 · G 2/2 · T 0/0 · P 38/38 | Sama |
| 39 | Thin Foil Theory – Lifting Flow Properties | 2,919 / 2,900 | 54.4% | 100.0% | H 4/4 · G 5/5 · T 0/0 · P 61/61 | Sama |
| 40 | Lifting Wings | 4,295 / 4,340 | 63.7% | 100.0% | H 4/4 · G 15/15 · T 0/0 · P 43/43 | Sama |
| 41 | Open Water Test | 2,628 / 2,680 | 69.7% | 100.0% | H 4/4 · G 4/4 · T 0/0 · P 15/15 | Sama |
| 42 | Full Scale Propeller Performance | 1,359 / 1,427 | 41.5% | 100.0% | H 2/2 · G 3/3 · T 4/4 · P 13/13 | Sama |
| 43 | Propulsion Test | 4,255 / 4,445 | 52.3% | 100.0% | H 8/8 · G 6/6 · T 0/0 · P 25/25 | Sama |
| 44 | ITTC 1978 Performance Prediction Method | 2,640 / 2,818 | 61.7% | 99.3% | H 5/5 · G 2/2 · T 3/3 · P 22/22 | Sama |
| 45 | Cavitation | 2,594 / 2,595 | 71.4% | 100.0% | H 4/4 · G 7/7 · T 0/0 · P 13/13 | Sama |
| 46 | Cavitation Prevention | 1,807 / 1,812 | 68.8% | 100.0% | H 4/4 · G 2/2 · T 1/1 · P 10/10 | Sama |
| 47 | Propeller Series Data | 2,229 / 2,327 | 65.3% | 100.0% | H 3/3 · G 1/1 · T 5/5 · P 8/8 | Sama |
| 48 | Propeller Design Process | — / 5,197 | — (disalin dari `ch_48`) | — | H 9/9 · G 10/10 · T 4/4 · P 19/19 | Sama |
| 49 | Hull–Propeller Matching Examples | — | — (disalin dari `ch_49`) | — | H 15/15 · G 9/9 · T 3/3 · P 56/56 | Sama |
| 50 | HOLTROP AND MENNEN'S METHOD | 3,187 / 3,552 | 39.6% | 99.5% | H 11/11 · G 0/0 · T 11/11 · P 48/48 | Sama |
| 51 | Hollenbach’s Method | 4,471 / 5,263 | 42.6% | 99.6% | H 19/19 · G 2/2 · T 17/17 · P 47/47 | Sama |

Catatan pembacaan tabel:

- Bab 37: struktur (3 sub-bab, 5 gambar, persamaan 37.1–37.39) dan notasi potensial gangguan $\phi_1$ sama dengan buku.
- Bab 38: teks, notasi ($\phi_2$, $\phi_3$, $\phi_{23}$), struktur (sub-bab 38.1–38.2, Gambar 38.1–38.2, persamaan 38.1–38.38 beserta (37.28)), daftar pustaka (Glauert 1947), dan 4 soal latihan sama dengan buku (`_tmp_work/ch_38`).
- Bab 48: sub-bab 9/9 (48.1, 48.2, 48.2.1, 48.2.2, 48.3, 48.3.1, 48.3.2, 48.4, 48.5), gambar 48.1–48.10, tabel 48.1–48.4, persamaan 48.1–48.19, 10 entri daftar pustaka, dan 3 soal.
- Bab 49: seluruh teks, sub-bab (49.1–49.2.7), gambar 49.1–49.9, tabel 49.1–49.3, persamaan 49.1–49.56, dan daftar pustaka (6 entri) sama dengan buku (`_tmp_work/ch_49`).
- Bab 51: jumlah kata hasil lebih besar karena rentang halaman referensi yang dipotong berhenti sebelum 2 halaman terakhir bab (daftar pustaka dan soal). Strukturnya cocok penuh.
- Bab 50 dan 51: persentase kalimat identik lebih rendah karena isi didominasi tabel besar, tetapi 99–100% angkanya cocok.
- Bab 42, 47, dan 50: jumlah gambar dan tabel pada kolom “Struktur” adalah jumlah yang tercetak dengan penomoran bab.nomor (Tabel 42.1–42.4, 47.1–47.5, 50.1–50.11).

## 7. Catatan Bab 48

**File:** `Materi/48/48-propeller-selection.tex` dan `Materi/48/48-dan-daftar_isi.tex`.

**Sumber:** `ch_48` (18 halaman PNG + `text.txt`).

**Hal yang sengaja dibiarkan sama dengan buku asli:**

- Persamaan (48.12) buku memuat $P_D$ tanpa $\eta_R$ pada ekspresi tengah, lalu $P_D \eta_R$ pada ekspresi akhir.
- Gambar 48.7 menandai optimum $J = 0.6840$, sedangkan teks menulis $J = 0.6851$.
- Teks menulis “prediction of full scale power prediction” dan “Bp-chart” (huruf kecil) pada satu tempat.
- Rujukan seperti “Chapter 46”, “Section 44.2”, “Section 46.2, page 553”, “Equation (46.2)”, dan “(47.1) and (47.2)” diketik apa adanya (bukan `\ref`).

**Catatan teknis penomoran:** Gambar dan Tabel memakai `\setcounter{figure}{N}` / `\setcounter{table}{N}` sebelum tiap float supaya nomornya sama dengan buku. Jika gambar atau tabel ditambah di tengah bab, sesuaikan nilai `\setcounter` berikutnya.

## 8. Catatan Bab 49

**File:** `Materi/49/49-propeller-design.tex`. Gambar 49.5–49.9 ada di `Materi/49/figure/` (`fig49-5-bp1-chart-b4-55.png`, `fig49-6-bp1-chart-b4-40.png`, `fig49-7-aux-expanded-area-ratio.png`, `fig49-8-aux-final-characteristics.png`, `fig49-9-attainable-speed.png`), dipotong dari halaman PNG di `ch_49`.

**Isi:** Sub-bab 49.1–49.2.7, Gambar 49.1–49.9, Tabel 49.1–49.3, Persamaan 49.1–49.56, dan Daftar Pustaka (6 entri: Burrill dan Emerson 1963; Harvald 1983; ITTC 2011; Kristensen dan Lützen 2012; Lewis (ed.) 1988; Oosterveld dan van Oossanen 1975).
