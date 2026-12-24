# CRUD SQLite dengan Ionic

Aplikasi mobile Ionic untuk mengelola daftar nama yang disimpan secara lokal pada perangkat dengan SQLite.

## Fitur

- Menambah, menampilkan, mengubah, dan menghapus nama
- Penolakan nama yang sudah terdaftar
- Aksi ubah dan hapus melalui gerakan geser pada daftar

## Teknologi

- Ionic 5
- Angular 10
- Cordova Android 9
- SQLite melalui `@ionic-native/sqlite`

## Cara Menjalankan

Prasyarat: Node.js yang kompatibel dengan Angular 10, Ionic CLI, Cordova, dan Android SDK.

```bash
git clone https://github.com/rifkihariyanto25/CrudSqlite_Ionic.git
cd CrudSqlite_Ionic
npm install
ionic cordova run android
```

## Catatan

- Plugin SQLite memerlukan perangkat atau emulator, sehingga fitur basis data tidak berjalan melalui `ionic serve` di peramban.
