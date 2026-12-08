# Navigation rules
Bina semua slide dahulu. Peta setiap menu kepada ID slide stabil, bukan URL rekaan. Pada setiap slide, pautkan keseluruhan shape jika disokong. Home → slide pertama; Previous → i-1 kecuali slide pertama (disabled); Next → i+1 kecuali terakhir (disabled atau Home). Tepat satu penanda aktif, breadcrumb dan nombor i/N. Jika navigasi seksyen, aktifkan seksyen yang mengandungi slide semasa. Penanda statik, bukan pengesanan runtime.

Untuk N slide dan N menu, jangka N² pautan menu, N pautan Home dan 2(N-1) pautan Previous/Next jika sempadan disabled. Tambah satu jika Next terakhir menjadi Home. Semak destinasi satu per satu, bukan jumlah sahaja. Selepas tambah/padam/susun semula, bina semula matriks dan audit.
