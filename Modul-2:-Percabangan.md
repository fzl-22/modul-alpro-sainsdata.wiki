# Daftar Isi
* Definisi Percabangan
* Percabangan dalam Bahasa C
  - Percabangan 'If'
  - Percabangan 'If-Else'
  - Percabangan 'If-Else If-Else'
  - Percabangan 'Switch-Case'
  - Percabangan Bersarang (_Nested Conditional_)

# Definisi Percabangan
Percabangan merupakan salah satu _control flow_ (selain percabangan, ada juga perulangan), yaitu cara kita mengatur jalannya perintah dan pemanggilan fungsi dalam suatu program. Dengan menggunakan percabangan, maka program dapat menjadi lebih 'pintar' karena dapat membuat keputusan berdasarkan kondisi yang diberikan. Agar dapat lebih mudah dipahami, berikut adalah contoh percabangan di dunia nyata:

````````
Jika (nilai siswa lebih dari 80), maka [siswa lulus].
Jika (nilai siswa lebih dari 70 dan kurang dari atau sama dengan 80), maka [siswa perlu remed].
Selain itu, [siswa tidak lulus].
````````

Kata-kata di dalam tanda kurung (...) menandakan kondisi yang harus dipenuhi agar perintah dalam tanda kurung siku [...] dapat dieksekusi. Dalam notasi _flowchart_, percabangan di atas dapat digambarkan seperti di bawah ini:

![Blank diagram](https://user-images.githubusercontent.com/96810584/196404482-875da77c-a62e-434f-9bab-05900ed9f3ee.png)

# Percabangan dalam Bahasa C

Dalam bahasa Python, percabangan dapat dituliskan menggunakan syntax utama `if`, `elif`, dan `else` dengan format sebagai berikut:

```````python
if condition1:
    statement1
elif condition2:
    statement2
elif condition3:
    statement3
else:
    statement4
```````
Penulisan format percabangan di atas memiliki syarat-syarat berikut:
1. Kondisi berupa ekspresi boolean.
2. Penulisan kondisi diakhiri dengan tanda colon `:`.
3. Statement-statement yang akan dieksekusi oleh suatu kondisi harus diberi indentasi.

## Percabangan 'If'
**Percabangan 'If'** merupakan _single alternative selection_, karena hanya memiliki satu pilihan keputusan. Perhatikan contoh berikut:

````````python
nilai = int(input("Masukkan Nilai Mahasiswa: "))

if nilai > 80:
    print("Predikat A")
print("Program telah selesai dijalankan")
````````

Perhatikan bahwa dari contoh di atas, maka dapat disimpulkan bahwa cara kerja dari percabangan `if` adalah sebagai berikut:
* Jika kondisi pada `if` bernilai `True`, maka perintah di dalamnya **akan dieksekusi**.
* Jika kondisi pada `if` bernilai `False`, maka perintah di dalamnya **tidak akan dieksekusi**. 

## Percabangan 'If-Else'

**Percabangan 'If-Else'** merupakan _dual alternative selection_, karena memiliki dua pilihan keputusan. Perhatikan contoh berikut:

`````````python
nilai = int(input("Masukkan Nilai Mahasiswa: "))

if nilai > 80:
    print("Predikat A")
else:
    print("Predikat Bukan A")
print("Program telah selesai dijalankan")
`````````

Dari contoh di atas, bisa disimpulkan bahwa cara kerja dari percabangan 'If-Else' adalah sebagai berikut:
* Jika kondisi pada `if` bernilai `True`, maka **perintah di dalam `if` tersebut akan dieksekusi**.
* Jika kondisi pada `if` bernilai `false`, maka **perintah di dalam `else` akan dieksekusi**.

Dengan kata lain, kondisi `else` memeriksa kondisi selain dari kondisi `if`. Apabila kondisi di dalam `if` adalah `nilai > 80`, maka kondisi di dalam `else` secara otomatis akan menjadi `nilai <= 80`. Contoh lain untuk menggambarkan kondisi `else` adalah sebagai berikut:

`````````python
nilai = int(input("Masukkan Nilai Mahasiswa: "))

if nilai > 80 and nilai <= 100:
    print("Predikat A")
else:
    print("Predikat Bukan A")
print("Program telah selesai dijalankan")
`````````
Dari contoh di atas, maka kondisi di dalam `else` secara otomatis akan menjadi `nilai <= 80 or nilai > 100`.

## Percabangan 'If-Elif-Else'

**Percabangan 'If-Elif-Else'** merupakan _multiple alternative selection_, karena memiliki lebih dari dua pilihan keputusan. Sebagai pengetahuan tambahan, kepanjangan dari `elif` adalah 'else if'. Untuk mengetahui cara kerjanya, perhatikan contoh berikut:

`````````python
nilai = int(input("Masukkan Nilai Mahasiswa: "))

if nilai > 80 and nilai <= 100:
    print("Predikat A")
elif nilai > 70 and nilai <= 80:
    print("Predikat B")
elif nilai > 60 and nilai <= 70:
    print("Predikat C")
elif nilai > 50 and nilai <= 60:
    print("Predikat D")
elif nilai >= 0 and nilai <= 50:
    print("Predikat E")
else:
    print("Nilai tidak valid")
print("Program telah selesai dijalankan")
`````````
Dari program di atas, dapat disimpulkan bahwa cara kerja percabangan 'If-Elif-Else' adalah sebagai berikut:
* Jika kondisi pada `if` bernilai `True`, maka **perintah di dalam `if` tersebut akan dieksekusi**.
* Jika kondisi pada `if` bernilai `False`, maka **kondisi dalam `elif` akan diperiksa**.
* Jika kondisi dalam `elif` bernilai `True`, maka perintah di dalamnya akan dieksekusi. Apabila bernilai `False`, maka _sequence_ selanjutnya akan dijalankan (apabila sequence selanjutnya adalah `elif` juga, maka ulangi langkah yang sama untuk `elif` tersebut).
* Apabila statement `else` ditambahkan di akhir, maka perintah di dalamnya akan dieksekusi ketika semua kondisi di dalam `if` dan `elif` sudah diperiksa dan semuanya bernilai `False`.

## Percabangan Bersarang (_Nested Conditional_)

**Percabangan bersarang** (_nested conditional_) adalah kasus ketika ada percabangan di dalam suatu percabangan. Kasus ini akan terjadi apabila terdapat percabangan lain di dalam perintah dari suatu percabangan. Agar lebih jelas, perhatikan kode program di bawah ini:

````````python
nilai = int(input("Masukkan Nilai Mahasiswa: "))

if nilai > 80 and nilai <= 100:
    print("Predikat A")
    if nilai == 100:
        print("Selamat! Mahasiswa mendapatkan nilai sempurna!")
    elif nilai == 99:
        print("Selamat! Nilai mahasiswa nyaris sempurna!")
    else:
        print("Selamat!")
elif nilai > 70 and nilai <= 80:
    print("Predikat B")
elif nilai > 60 and nilai <= 70:
    print("Predikat C")
elif nilai > 50 and nilai <= 60:
    print("Predikat D")
elif nilai >= 0 and nilai <= 50:
    print("Predikat E")
else:
    print("Nilai tidak valid")
print("Program telah selesai dijalankan")
````````

Cara kerja percabangan bersarang (_nested conditional_) tetap sama dengan semua jenis percabangan yang telah dijelaskan sebelumnya. Perbedaannya hanya terletak pada tempatnya yang berada di dalam percabangan lain.

# Soal Pemanasan 

Bagus akan segera mengikuti UAS mata kuliah Algoritma Pemograman, tapi dia sedang sakit dan khawatir tidak akan memperoleh hasil Ujian yang memuaskan. Pembobotan nilai pada UAS diatur sebagai berikut :

1. UTS memiliki bobot 35%
2. UAS memiliki bobot 35%
3. Tugas Harian memiliki bobot 10%
4. Tugas Besar memiliki bobot 20%

Sebagai mahasiswa ambis Bagus ingin mendapat nilai indeks A pada matakuliah ini, Jika ia sudah mengetahui aspek penilaian mata kuliah ini. Jika minimal yang dibutuhkan untuk mencapai indeks *A adalah 75*. bantulah Bagus agar mendapat nilai A dan tentukanlah berapa nilai UAS minimal yang ia perlukan untuk mendapatkan indeks nilai A dengan pembulatan dalam 2 desimal!

_Keterangan_
Jangan sampai input melebihi dari angka 100 karena secara logika nilai UAS tidak ada yang melebihi angka 100