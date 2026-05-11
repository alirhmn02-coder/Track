# Security Specification - Artha AI

## Data Invariants
1. Transaksi harus memiliki `type` (pemasukan/pengeluaran), `amount` (positif), `category`, `description`, `date`, dan `timestamp`.
2. Pengguna hanya bisa membaca dan menulis data di dalam subkoleksi mereka sendiri (`/users/{userId}/...`).
3. Field `timestamp` harus diset saat pembuatan dan tidak boleh diubah (atau harus valid).

## The Dirty Dozen Payloads
1. Mencoba membaca transaksi milik user lain.
2. Mencoba membuat transaksi dengan nominal negatif.
3. Mencoba menyuntikkan field asing ke dalam transaksi.
4. Mencoba mengubah jenis transaksi (income -> expense) setelah dibuat.
5. Mencoba memasukkan string super besar (>1MB) ke dalam deskripsi.
6. Mencoba menghapus data user lain.
7. Mencoba membuat transaksi tanpa kategori.
8. Mencoba mengubah ID transaksi di dalam payload.
9. Mencoba melewati limitasi array items (>100 item).
10. Mencoba memasukkan karakter aneh ke ID dokumen.
11. Mencoba mengakses data tanpa login.
12. Mencoba mengubah field `timestamp` ke waktu masa depan yang jauh.
