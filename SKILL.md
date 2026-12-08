---
name: interactive-presentation-skill
description: Rancang, bina, sunting dan audit PowerPoint atau Google Slides dengan sidebar kiri, hyperlink dalaman, penanda halaman aktif dan navigasi Previous/Home/Next. Gunakan apabila pengguna meminta slide navigasi, template interaktif atau pembentangan seperti dashboard.
---
# Universal Interactive Presentation Skill V1.0

## Prinsip wajib
- Hasilkan fail sebenar jika alat tersedia; jangan menyamakan mockup dengan fail siap.
- Semua menu menuju destinasi sebenar; tepat satu penanda aktif setiap slide. Tiada VBA atau macro.
- Kekalkan kandungan editable, sumber asal dan ketepatan fakta. Jangan reka rujukan atau URL.
- Laporkan batasan alat, keputusan reka bentuk dan ujian yang belum dibuat.

## Input dan kelulusan
Dapatkan tajuk, sumber, audiens, tujuan, bahasa, bilangan slide, jenis template/pembentangan lengkap, format dan tema. Default: 10 slide, 16:9, Universal Premium. Tanya hanya maklumat penting yang hilang. Bentangkan storyboard, mockup, pemetaan menu dan output sebelum pembangunan; kelulusan sedia ada mencukupi.

## Workflow SPARK
1. **Study:** analisis sumber, audiens dan objektif; tandakan fakta yang perlu disahkan.
2. **Plan:** isi `templates/storyboard.md` dan `templates/navigation-matrix.md`; pilih navigasi per slide atau per seksyen jika menu terlalu panjang.
3. **Arrange:** gunakan `references/design-system.md`; sidebar 23%, kandungan 77%; pastikan semua label muat.
4. **Render:** ikut `references/navigation-rules.md` dan panduan platform. Bina semua slide dahulu, kemudian pautkan butang kepada ID slide sebenar. Gunakan alat authoring yang tersedia.
5. **Kickstart:** laksanakan `checklists/quality-assurance.md`; baiki dan uji semula. Berikan fail yang benar-benar wujud, matriks dan panduan suntingan.

## Pemilihan modul
- PowerPoint: `references/powerpoint-guide.md`.
- Google Slides: `references/google-slides-guide.md`.
- Prompt asal: `templates/master-prompt.md`.
- Contoh: `examples/example-presentation.md`.

## Output dan kriteria siap
PPTX editable; POTX jika disokong dan diminta; Google Slides native jika akses tersedia; PDF rujukan jika disokong; preview, matriks, panduan suntingan dan laporan QA. Jangan mendakwa ujian klik sebenar jika hanya XML diperiksa. Jika alat tidak tersedia, berikan langkah manual dan nyatakan output yang tidak dapat dihasilkan.
