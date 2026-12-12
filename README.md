# Sesap Jingga (versi resmi)

Aplikasi kasir dan pemesanan dengan akun (email atau Google), data tersimpan di Google Firebase (cloud, realtime), dan bisa dipasang di Android sebagai aplikasi (PWA).

## 1. Siapkan Firebase (gratis)
1. Buka https://console.firebase.google.com, klik **Add project**, beri nama `sesap-jingga`.
2. **Build > Authentication > Get started**, aktifkan **Email/Password** dan **Google**.
3. **Build > Firestore Database > Create database** (mode production, lokasi `asia-southeast2` Jakarta).
4. Tab **Rules** di Firestore: tempel isi file `firestore.rules`, lalu **Publish**.
5. **Project settings (ikon roda gigi) > Your apps > ikon Web `</>`**, daftarkan app, salin `firebaseConfig`.
6. Tempel nilainya ke `FIREBASE_CONFIG` di `index.html`.

## 2. Jadikan dirimu Kasir
1. Buka aplikasi, **Daftar** dengan akunmu (atau masuk dengan Google).
2. Di Firebase **Firestore > koleksi `users`**, buka dokumen akunmu, ubah field `role` dari `pelanggan` menjadi `kasir`.
3. Keluar lalu masuk lagi. Menu **Pesanan** kini menjadi Dashboard Kasir.

## 3. Hosting lewat GitHub Pages
1. Buat repository baru di GitHub, unggah semua file di folder ini.
2. **Settings > Pages > Branch: main / (root) > Save**.
3. Tunggu sekitar 1 menit, link web: `https://USERNAME.github.io/NAMA-REPO/`.
4. Di Firebase **Authentication > Settings > Authorized domains**, tambahkan `USERNAME.github.io` (wajib agar login Google berfungsi).

## 4. Pasang di Android
Buka link web di Chrome Android, ketuk menu titik tiga, lalu **Install app** (atau **Add to Home screen**). Ikon Sesap Jingga muncul di layar utama dan berjalan layar penuh. Untuk file APK, masukkan link webmu ke https://www.pwabuilder.com.

## Backup
Data otomatis tersimpan di Firebase (Google Cloud). Kasir juga bisa klik **Unduh Backup (JSON)** di halaman Pesanan.

## Yang perlu diganti
Nomor rekening, nomor e-wallet, dan QRIS di `index.html` masih contoh.
