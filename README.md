# Data Diri

Nama        : Aditya Fathan Naufaldi<br>
NIM         : H1D023076<br>
Shift Lama  : F<br>
Shift Baru  : B

# Demo Aplikasi  

![Demo](demo.gif)

# Alur Aplikasi

1. Input Data 
Pengguna mengisi form di `FormDataPage` menggunakan `TextEditingController` untuk `nama`, `nim`, dan `tahunLahir`.

2. Validasi & Kirim Data
Setelah tombol "Simpan & Lihat" ditekan, fungsi `_simpan()` akan memvalidasi data, lalu mengirimnya ke `TampilDataPage`:
   ```dart
   Navigator.push(
     context,
     MaterialPageRoute(
       builder: (_) => TampilDataPage(
         nama: _namaController.text,
         nim: _nimController.text,
         tahunLahir: int.parse(_tahunController.text),
       ),
     ),
   );
   ```

3. Terima & Tampilkan Data
TampilDataPage menerima data lewat konstruktor:
```dart
const TampilDataPage({z
    required this.nama,
    required this.nim,
    required this.tahunLahir,
});
```
Data kemudian ditampilkan di tampilan, dan usia dihitung otomatis:
```dart
int get usia => DateTime.now().year - tahunLahir;
```

