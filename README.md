Teka Teki Multiplayer - Run Instructions

Cara menjalankan:
1. Buka file `index.html` di browser (double-click atau `File -> Open` pada browser).
2. Masukkan nama pada layar awal lalu tekan `Mulai Game`.
3. Jawab soal; nama dan skor akan tersimpan otomatis di `localStorage`.
4. Setelah selesai permainan, pilih `Selesai` untuk melihat leaderboard di `leaderboard.html`.

Reset simpanan (opsional):
- Dari halaman `leaderboard.html`, gunakan tombol `Reset Simpanan` untuk menghapus data leaderboard.
- Atau buka DevTools (F12) → Console, jalankan:

```javascript
localStorage.clear();
``` 

Catatan:
- Aplikasi berjalan sebagai file statis (tanpa server) di browser modern.
- Pastikan `index.html` dan `leaderboard.html` berada di folder yang sama.
