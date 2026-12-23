# pemrograman2-25183207029-Studi-kasus2
  **Nama:** M ABDI GUSTI AWWABI
- **NPM:** 25183207029
- **Program Studi:** Pendidikan Teknologi Informasi
  Cara Menjalankan Program

1. Buka folder project menggunakan VS Code.
2. Buka Terminal.
3. Compile program dengan perintah:
   javac *.java
4. Jalankan program:
   java Main
5. Hasil pembayaran akan ditampilkan pada Terminal.

screenshot output:

<img width="518" height="351" alt="Screenshot 2026-12-23 070456" src="https://github.com/user-attachments/assets/d7edc2bf-df6c-4e64-ad1f-75260e5ba6da" />

1. Apa fungsi interface Pembayaran pada program ini?
2. Apa yang terjadi jika class Tunai tidak membuat method bayar?
Jawaban:
1.ika class Tunai mengimplementasikan interface Pembayaran tetapi tidak membuat implementasi method bayar(int jumlah), maka program akan mengalami compilation error.

Hal ini terjadi karena setiap class yang menggunakan keyword implements wajib mengimplementasikan seluruh method abstrak yang terdapat pada interface tersebut.

Pengecualian berlaku jika class Tunai dideklarasikan sebagai abstract class. Namun, dalam studi kasus ini, class Tunai dibuat sebagai class biasa sehingga wajib menyediakan implementasi method bayar().
2.Jika class Tunai mengimplementasikan interface Pembayaran tetapi tidak membuat implementasi method bayar(int jumlah), maka program akan mengalami compilation error.

Hal ini terjadi karena setiap class yang menggunakan keyword implements wajib mengimplementasikan seluruh method abstrak yang terdapat pada interface tersebut.

Pengecualian berlaku jika class Tunai dideklarasikan sebagai abstract class. Namun, dalam studi kasus ini, class Tunai dibuat sebagai class biasa sehingga wajib menyediakan implementasi method bayar().
