# Pemrogaman2-25183207035-Studi-kasus1
Nama; Muhammad Akhsana Sabil
NIM; 25183207035
Kelass; 3A
jawaban;
1.	Class Kendaraan dibuat abstract karena "kendaraan" hanyalah konsep umum. Di rental ini yang nyata disewakan adalah mobil atau motor, dan cara hitung biayanya berbeda, sehingga hitungBiayaSewa() tidak bisa diisi secara umum. Abstract class berfungsi sebagai kerangka yang memaksa subclass mengimplementasikan method tersebut. Jika menulis new Kendaraan(...), kompilasi gagal dengan error seperti "Kendaraan is abstract; cannot be instantiated", karena abstract class tidak boleh dibuat objeknya secara langsung.

2.	Dengan satu array/list bertipe Kendaraan, semua jenis kendaraan bisa diproses dengan satu perulangan dan satu pemanggilan hitungBiayaSewa(). Java otomatis memilih versi method milik Mobil atau Motor (polymorphism). Kode jadi lebih ringkas, dan jika nanti ada jenis baru (misalnya Bus) cukup membuat subclass baru tanpa mengubah perulangan di Main.
