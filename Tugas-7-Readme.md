1. Widget tree adalah struktur pohon yang berisi widget bertingkat.Parent (induk) : widget yang membungkus atau berada satu tingkat di atasnya. Child (anak) : widget yang berada di dalam widget lain

2.Scaffold : Menyediakan struktur dasar halaman (AppBar, body, floating button, drawer).AppBar :Menampilkan bar di bagian atas berisi judul.Padding: Memberikan jarak di sekitar widget child.Column: Menyusun widget secara vertikal.Row: Menyusun widget secara horizontal.
Center	Menempatkan widget child tepat di tengah.SizedBox: Memberi jarak/ruang kosong. GridView.count :	Menampilkan daftar widget dalam bentuk grid berjumlah tetap (misal 3 kolom).Padding : Memberi jarak di sekitar idget. InkWell : Memberikan efek ripple saat ditekan (onTap).SnackBar : Notifikasi kecil di bawah layar. ScaffoldMessenger : Mengatur tampilan SnackBar.

3.MaterialApp adalah widget utama yang:Mengatur tema aplikasi (warna, font), Mengatur routing/navigation,Mengatur title aplikasi, Membungkus seluruh aplikasi dengan Material Design.Karena banyak widget Flutter, seperti Scaffold, AppBar, SnackBar, membutuhkan material ancestor agar dapat bekerja dengan benar.Dengan menjadikan MaterialApp sebagai root, seluruh widget di dalam aplikasi otomatis mendapat akses ke:Theme.of(context), ScaffoldMessenger, Navigator, Material styling.

4.StatelessWidget : Tidak menyimpan state atau data yang berubah.UI hanya bergantung pada data awal.Build hanya dipanggil kembali jika parent meminta rebuild.
Contoh:Text, Icon, ItemCard 
StatefulWidget: Menyimpan state yang bisa berubah selama aplikasi berjalan.
Cocok untuk:form input,counter, animasi, data dinamis.
Memilihi statelesswidget ketika data pasti atau UI tidak berubah sedangkan menggunakan statefulwidget ketika UI berubah ketika ada interaksi dari user.

5.Buildcontext adalah objek yang menyimpan lokasi widget dimalam sebuah widget tree.contoh penggunaannya : 
- Theme.of(context) : ambil tema
- Navigator.of(context) : navigasi
- ScaffoldMessenger.of(context) : snackbar
- MediaQuery.of(context) :  ukuran layar

6. hot reload adalah memperbarui kode tanpa menghapus state aplikasi sedangkan hot restart adalah seperti menjalankan aplikasi dari awal.