# Aplikasi Push Notification FCM HTTP v1 & Detail Notifikasi (Pertemuan 9)

Aplikasi mobile berbasis **Flutter** (`mobile_9`) yang terintegrasi dengan **Firebase Cloud Messaging (FCM)**, **Flutter Local Notifications**, **Firebase Authentication**, dan backend **PHP** (`php/index.php` menggunakan FCM HTTP v1) untuk mengirim dan menampilkan notifikasi *push* lengkap dengan gambar dan data *payload* pada layar detail[cite: 7, 8].

## Identitas Mahasiswa
- **Nama:** Fadhil Hidayattulloh
- **NIM:** 1124160087
- **Kelas:** Software Engineering 2

---

## Screenshot Aplikasi

| Halaman Login | Halaman Informasi Akun | Web PHP Sender | Halaman Detail Notifikasi |
| :---: | :---: | :---: | :---: |
| ![Halaman Login](mobile_9/screenshot/login.png) | ![Halaman Informasi Akun](mobile_9/screenshot/home.png) | ![Web PHP Sender](mobile_9/screenshot/web.png) | ![Halaman Detail Notifikasi](mobile_9/screenshot/notif.png) |


---

## Fitur Utama
1. **Autentikasi & Manajemen Sesi (`AuthWrapper`, `LoginPage`, `UserInfoScreen`):**
   - Mengelola alur masuk pengguna dan menampilkan informasi akun Firebase (`displayName`, `email`, `uid`, status verifikasi email, waktu pembuatan/login terakhir) serta dukungan `photoUrl` pada `CircleAvatar`.
   - Menyediakan kartu `FcmTokenCard` untuk menyalin FCM token perangkat dan tombol logout.
2. **Layanan Notifikasi & Navigasi (`NotificationService`):**
   - Menginisialisasi `FirebaseMessaging` dan `flutter_local_notifications` dengan channel Android `high_importance_channel`.
   - Menangani pesan notifikasi pada kondisi *foreground*, *background*, dan *terminated*, serta membuka `NotificationDetailScreen` saat notifikasi diklik.
   - Mengambil URL gambar dari `RemoteMessage` (`android.imageUrl`, `apple.imageUrl`, atau `data`) agar ikut terkirim ke layar detail.
3. **Halaman Detail Notifikasi & Web Pengirim PHP (`NotificationDetailScreen` & `php/index.php`):**
   - Menampilkan judul, isi pesan, gambar dalam bingkai kotak persegi berukuran sedang (`180 x 180`), serta *data payload* tambahan (`kategori`, `id_pesan`, dan lainnya).
   - Backend PHP (`php/index.php`) membuat OAuth 2.0 access token dari service account dan mengirim pesan ke endpoint FCM HTTP v1 (`token` atau `topic`).

---

## Struktur Folder
```text
pertemuan_9/
├── mobile_9/
│   ├── android/
│   ├── ios/
│   ├── lib/
│   │   ├── screens/
│   │   │   ├── login_page.dart
│   │   │   └── user_info_screen.dart
│   │   ├── widgets/
│   │   │   └── auth_wrapper.dart
│   │   ├── fcm_token_card.dart
│   │   ├── firebase_options.dart
│   │   ├── main.dart
│   │   ├── notification_detail_screen.dart
│   │   └── notification_service.dart
│   ├── screenshot/
│   ├── test/
│   ├── pubspec.yaml
│   └── README.md
├── php/
└── .gitignore
