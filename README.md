# Form Data Mahasiswa

Aplikasi Flutter sederhana untuk menginput dan menampilkan data mahasiswa (Nama, NIM, dan Tahun Lahir).

## Penjelasan Proses Passing Data

### 1. Pengumpulan Data dari Form
Pada file `ui/form_data.dart`, data dikumpulkan menggunakan **TextEditingController**:
```dart
final _namaController = TextEditingController();
final _nimController = TextEditingController();
final _tahunController = TextEditingController();
```

Controller ini terhubung dengan TextField masing-masing untuk mengambil input dari user.

### 2. Pengiriman Data Melalui Navigator
Ketika tombol "Simpan" ditekan, data diambil dari controller dan dikirim ke halaman tampilan menggunakan **Navigator.push()**:
```dart
String nama = _namaController.text;
String nim = _nimController.text;
int tahun = int.parse(_tahunController.text);

Navigator.of(context).push(MaterialPageRoute(
    builder: (context) =>
        TampilData(nama: nama, nim: nim, tahun: tahun)));
```

### 3. Penerimaan Data di Halaman Tampilan
Pada file `ui/tampil_data.dart`, data diterima melalui **constructor** widget:
```dart
class TampilData extends StatelessWidget {
  final String nama;
  final String nim;
  final int tahun;

  const TampilData({
    Key? key,
    required this.nama,
    required this.nim,
    required this.tahun,
  }) : super(key: key);
```

Parameter `required` memastikan bahwa data harus dikirimkan saat membuat widget TampilData.

### 4. Penggunaan Data
Data yang diterima kemudian digunakan untuk ditampilkan di UI dan melakukan kalkulasi (seperti menghitung umur):
```dart
final int umur = DateTime.now().year - tahun;
```

## Alur Passing Data
```
FormData (form_data.dart)
    ↓
[User mengisi form]
    ↓
[User menekan tombol Simpan]
    ↓
[Data diambil dari TextEditingController]
    ↓
[Navigator.push dengan parameter data]
    ↓
TampilData (tampil_data.dart)
    ↓
[Data diterima melalui constructor]
    ↓
[Data ditampilkan di UI]
```

## Struktur Folder
```
lib/
├── main.dart           # Entry point aplikasi
└── ui/
    ├── form_data.dart  # Halaman form input data
    └── tampil_data.dart # Halaman tampilan hasil data
```

## Screenshot Aplikasi

### 1. Halaman Input Data (Form)
Halaman form untuk memasukkan data mahasiswa:

![Form Input Data](form_input.png)

**Tampilan Form:**
- Field input Nama
- Field input NIM
- Field input Tahun Lahir
- Tombol Simpan untuk mengirim data

### 2. Halaman Input Data dengan Data Terisi
Contoh ketika user mengisi form:

![Form dengan Data](form_filled.png)

**Data yang diinput:**
- Nama: Athallah Tsany Satriyaji
- NIM: H1D023013
- Tahun Lahir: 2005

### 3. Halaman Tampilan Data (Perkenalan)
Halaman hasil yang menampilkan data dalam bentuk paragraf:

![Tampilan Data](perkenalan.png)

**Output:**
"Nama saya Athallah Tsany Satriyaji, NIM H1D023013, dan umur saya adalah 20 tahun"
