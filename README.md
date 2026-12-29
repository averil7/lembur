# Hitung Lembur

Kalkulator upah lembur di browser. Isi gaji pokok, catat tanggal dan jam lembur, lalu lihat upahnya langsung beserta rincian tiap jam.

**Buka webnya: [lembur-pi.vercel.app](https://lembur-pi.vercel.app)**

![Tampilan di komputer](docs/desktop.png)

<details>
<summary>Tampilan di ponsel</summary>
<br>
<img src="docs/ponsel.png" alt="Tampilan di ponsel" width="320">
</details>

Angka pada gambar hanya contoh.

## Cara pakai

1. Isi **gaji pokok per bulan**, lalu klik **Mulai catat lembur**.
2. Ketuk kalender untuk memilih tanggal. Sabtu dan Minggu otomatis dihitung sebagai libur.
3. Isi jumlah jam. Setengah jam ditulis `2,5`.
4. Untuk tanggal merah di hari kerja, pilih **Libur** secara manual.
5. Klik **Tambah lembur** untuk entri berikutnya, atau **Salin rincian** untuk mengirim hasilnya lewat chat.

## Rumus

Upah per jam = gaji pokok ÷ 173

| Jenis hari | Jam pertama | Jam berikutnya | Potongan istirahat |
|---|---|---|---|
| Hari biasa | 1,5 × | 2 × | 1 jam, jika lembur 3 jam atau lebih |
| Weekend dan tanggal merah | 2 × | 2 × | Tidak ada |

Setelah dipotong istirahat, jam dibulatkan ke atas ke jam penuh. Batas istirahat dan pembulatan bisa diubah atau dimatikan di **Aturan hitungan**.

**Contoh:** gaji pokok Rp5.190.000, jadi upah per jam Rp30.000.

| Lembur | Jam dibayar | Pengali | Upah |
|---|---|---|---|
| Selasa, 5 jam | 4 | 1,5 + 2 + 2 + 2 = 7,5 | Rp225.000 |
| Sabtu, 7 jam | 7 | 7 × 2 = 14 | Rp420.000 |
| Kamis, 2,5 jam | 3 | 1,5 + 2 + 2 = 5,5 | Rp165.000 |
| **Total** | | **27** | **Rp810.000** |

> [!NOTE]
> Aturan ini mengikuti kebiasaan satu kantor. PP 35/2021 memakai pengali lebih tinggi (3 × dan 4 ×) untuk lembur panjang di hari libur, dan itu belum dihitung di sini.

## Privasi

Gaji dan catatan lembur hanya disimpan di browser (`localStorage`). Tidak ada server, akun, atau pelacak. Font dimuat dari Google Fonts.

## Menjalankan dan mengubah

Seluruh aplikasi ada di `index.html`, tanpa instalasi atau proses build. Buka file itu di browser untuk mencobanya.

Untuk memasang versi sendiri, fork repo ini lalu impor di [Vercel](https://vercel.com/new) dengan preset **Other**.
