LAPORAN -- versi terpisah per section
=====================================
Proposal Tugas Akhir: Analisis Engine-Propeller Matching Kapal Container 160 TEUs
(Daffa Gabillah Maulana Gapur, PPNS 2026)

ISI FOLDER
  main.tex          Berkas utama; memanggil semua bagian lewat \subfile{...}
  preamble.tex      Preamble asli (isinya tidak diubah) + satu blok baru
                    "PEMISAHAN FILE" di bagian paling bawah
  references.bib    Daftar pustaka (tidak diubah)
  Cover_TA.tex/.pdf Cover mandiri. main.tex memanggil Cover_TA.pdf lewat \includepdf.
                    Bila cover diubah, kompilasi Cover_TA.tex dulu (XeLaTeX).
  ppns_logo.pdf, logoppns_politeknik_perkapalan.webp   logo untuk cover
  00-frontmatter/   01-halaman-judul-ringkasan, 02-lembar-pengesahan, 03-nomenklatur
  01-pendahuluan/ 02-tinjauan-pustaka/ 03-metodologi-penelitian/
      00-bab/                    00-bab.tex (\chapter) dan 00-dan-daftar_isi.tex
      <NN>-<nama-section>/       SATU FOLDER PER SECTION
          <NN>-<nama-section>.tex   isi section
          <NN>-dan-daftar_isi.tex   "main mini": Daftar Isi + section ini + Daftar Pustaka

CARA KOMPILASI (XeLaTeX; baris "% !TeX program = xelatex" sudah ada di tiap file)
  Seluruh laporan : buka main.tex
                    XeLaTeX -> BibTeX -> XeLaTeX -> XeLaTeX (tambah 1x XeLaTeX
                    bila lebar kolom longtable belum stabil)
  Satu section    : buka <NN>-dan-daftar_isi.tex di folder section-nya
                    XeLaTeX -> BibTeX -> XeLaTeX -> XeLaTeX
                    (Daftar Pustaka hanya memuat entri yang disitasi di section itu;
                    peringatan "Citation tanpa_kutipan undefined" itu normal.)
                    Alternatif: buka <NN>-<nama-section>.tex langsung (XeLaTeX 2x).
  Frontmatter     : buka berkas di 00-frontmatter/ langsung (XeLaTeX).

CATATAN
  - Font: Times New Roman dan Trebuchet MS (Windows), seperti berkas asli.
  - Saat dikompilasi sendiri, nomor bab/section diatur otomatis lewat
    \sbfstandalone{bab}{section} (mis. Tahanan Kapal tetap bernomor 2.4).
  - Rujukan \ref ke section lain tampil "??" bila dikompilasi sendiri. Hanya satu:
    03-metodologi-penelitian/05-langkah-penelitian merujuk \ref{eq:KT-kapal}
    (persamaan di 02-tinjauan-pustaka/08). Di main.tex rujukan itu benar.
    Nomor persamaan/tabel/gambar saat mandiri dihitung dari awal file tsb.
  - Cover dipanggil langsung dari main.tex (bukan \subfile) karena \includepdf
    tidak menemukan PDF bila dipanggil dari dalam \subfile.
  - Menambah section baru: salin folder section lain, ubah isi dan nomor
    (\sbfstandalone di file section, \setcounter di -dan-daftar_isi), lalu tambah
    baris \subfile{...} di main.tex.
  - UKURAN FONT: berkas asli memiliki dua \small yang tidak pernah ditutup
    (di section 2.7 sebelum tabel B-Series 4 daun, dan di section 3.4 Jadwal),
    sehingga di PDF lama semua teks setelahnya berukuran kecil sampai akhir
    dokumen. \subfile membungkus tiap file dalam group, sehingga kebocoran itu kini
    berhenti di akhir file tsb: section 2.8 dst. tampil 12 pt dan nomor halaman
    Daftar Isi bergeser ~1 halaman. Sumber TIDAK diubah. Untuk membatasi \small
    hanya pada tabel, bungkus dengan { \small \begin{longtable}...\end{longtable} }.
  - Kunci sitasi "prihandanu2022" belum ada di references.bib (sudah demikian di aslinya).
  - Paket debug showframe dan layout masih aktif di preamble (seperti aslinya).
  - File .aux/.log/.pdf lama dan Proporsal_TA_Container.* tidak disertakan.
