# Daftar isi
* 1.1 Aturan Penulisan Syntax
* 1.2 Variabel dan Tipe Data
* 1.3 Input dan Output
* 1.4 Operator dalam Python
* 1.5 Soal Pemanasan 

# 1.1 Aturan Penulisan Syntax 

## - Penulisan Statement Pada Python 

Statement adalah sebuah intruksi atau kalimat perintah yang akan dieksekusi oleh komputer.

_Contoh_ :
`````python
print("Halo dunia")
Nama = "Budi Santoso"
`````

Contoh di atas merupakan penulisan statement dalam Python yang benar. Sebenarnya, teman-teman bisa menuliskan statement menjadi satu baris dengan titik koma 

_Contoh_ :
`````python
print("Halo dunia") ; Nama = "Budi Santoso"
`````

Tapi menurut beberapa style guide Python, tidak dianjurkan menulis lebih dari satu statement dalam satu baris. Karena akan sulit dibaca.

## - Penulisan String pada Python

String adalah teks atau kumpulan dari karakter. String biasanya dituliskan dengan dibungkus oleh tanda petik `""`. Dalam Python, string bisa dibungkus menggunakan tanda petik tunggal `''` ataupun tanda petik ganda `""`

_Contoh_ :

`````python
statement = "aku sayang mama"
teks = 'aku sayang papa'
`````
## - Penulisan Case pada python 

Pada syntax Python penulisan case sangat berpengaruh, oleh karena itu syntax Python disebut **_Case Sensitive_**. Case yang dimaksud di sini adalah besar kecilnya huruf pada **_variabel_**.

_Contoh_ :

`````python
judul = "Aku suka kamu"
Judul = "Kamu suka dia"
`````

Pada contoh di atas, variabel `judul` dan `Judul` adalah dua variabel yang berbeda. 

## - Penulisan Komentar 

Cara penulisan komentar pada python adalah dengan cara menuliskan tulisan dengan awalan tanda pagar `#`.

_Contoh_ : 

`````python
# ini contoh menggunakan komentar 
# kalian bisa mengetik apa saja tanpa merusak kode kalian
`````

# 1.2 Variabel dan tipe data

## - Variabel 

Variabel merupakan tempat menyimpan data, sedangkan tipe data adalah jenis data yang tersimpan dalam variabel. Variabel bersifat _mutable_, artinya nilainya bisa berubah-ubah.

### > Cara membuat variabel dalam Python 

Variabel ditulis dengan format : ````` variabel = <nilai> `````  

`<nilai>` dapat diisi data yang kalian inginkan, misalnya string (`str`), integer (`int`), list, dan lain-lain. 

_Contoh_ : 

`````python
variabel = "ini string"
ini_interger = 69
`````

kalian bisa melihat output dari variabel yang kalian buat dengan menggunakan `print`

`````python
print(variabel)
print(ini_interger)
`````

dan akan menghasilkan output 

![image](https://user-images.githubusercontent.com/87255839/194986248-a44668bb-689a-4a61-a7f2-9606366406cf.png)

### > Aturan menulis variabel

- Nama variabel boleh diawali menggunakan huruf atau garis bawah `_`. Contoh: `nama, _nama, namaKu, nama_variabel`
- Karakter selanjutnya dapat berupa huruf, garis bawah `_` atau angka. Contoh: `__nama, n2, nilai1`
- Variabel tidak boleh dimulai dengan angka ataupun simbol.
- Variabel tidak boleh berupa kata kunci (_keyword_) yang ada dalam Python 

Yang dimaksud keyword contohnya adalah sebagai berikut: 
`````python
if, else, while, for, dan masih banyak lagi
`````

## - Tipe Data 

Tipe data adalah jenis-jenis nilai yang dapat ditampung oleh variabel. Python sendiri mempunyai tipe data yang cukup unik bila kita bandingkan dengan bahasa pemrograman yang lain.

Macam-macam **Tipe Data** dalam python : 
#### > Tipe Data Angka 

* `int` (_integer_): bilangan bulat, contoh : `32, 22, 12, 10, dsb`.
* `float` (_floating point_): bilangan real, contoh : `1.3, 4.2, 22.3, dsb`.

_Contoh_ : 

`````python
ini_integer = 69 #tipe int
ini_float = 23.12 #float
ini_eksponen = 3e3 #float 3000.0, huruf e artinya eksponen 10
`````

#### > Tipe Data Teks 

* `char` (_character_): Karakter, contoh `'R'`.
* `str` (_string_): Kumpulan karakter, contoh `"aku lagi makan"`.

Penulisan tipe data teks harus diapit dengan tanda petik. Bisa menggunakan petik tunggal `('...')`, ganda `("...")`, dan tiga `('''...''' atau """...""")`.

_Contoh_ : 

`````python
nama = "Ivan"
jenis_kelamin = 'L'
alamat = """ Jl. Suka Karya, No 32. RT Kode, Kelurahan Mawar, Jakarta """
agama = 'Islam'

print(nama, jenis_kelamin, alamat, agama)
`````
akan menghasilkan output : 

![image](https://user-images.githubusercontent.com/87255839/194997145-31b1fd4a-a627-4b5d-aa97-4fcc44761a55.png)

#### > Tipe Data Boolean

Tipe data boolean adalah tipe data yang hanya memiliki dua nilai yaitu `True` dan `False` atau `0` dan `1`. Dalam penulisan `True` dan `False`, awalan harus menggunakan huruf kapital dan **tanpa tanda petik** `''` agar tipe data tidak bernilai string.

_Contoh_ : 

`````python
Bergerak  = True 
Gerak = False
`````
**_berikut contoh penggunaan tipe data_**

`````python
# Program biodata penduduk desa X
# membuat variabel beserta isinya (nilainya)
nama = "Hartono"
alamat = 'Mataram'
umur = 19
tinggi = 170.5
menikah = False
# mencetak isi variabel
print ("Nama : ", nama)
print ("Alamat : ", alamat)
print ("Umur : ", umur)
print ("Tinggi : ", tinggi)
if(menikah):
    print ("Status: menikah")
else:
    print ("Status: belum menikah")
`````

Kode di atas akan menghasilkan output : 

![image](https://user-images.githubusercontent.com/87255839/195006298-51854f20-254b-47ce-9116-48c9c343d1dd.png)

#### > Tipe data Lainnya 

Tipe Data | Keyword | Contoh | Penjelasan
-- | -- | -- | --
Boolean | `bool` | True atau False | Menyatakan benar (`True`) yang bernilai 1, atau salah (`False`) yang bernilai 0
String | `str` | "Ayo belajar Python" | Menyatakan karakter/kalimat bisa berupa huruf angka, dll (diapit tanda " atau ')
Integer | `int` | 25 atau 1209 | Menyatakan bilangan bulat
Float | `float` | 3.14 atau 0.99 | Menyatakan bilangan yang mempunyai koma.
Hexadecimal | `hex` | 9a atau 1d3 | Menyatakan bilangan dalam format heksa (bilangan berbasis 16)
Complex | `complex` | 1 + 5j | Menyatakan pasangan angka real dan imajiner
List | [...] | ['xyz', 786, 2.23] | Data untaian yang menyimpan berbagai tipe data dan isinya bisa diubah-ubah
Tuple | (...) | ('xyz', 768, 2.23) | Data untaian yang menyimpan berbagai tipe data tapi isinya tidak bisa diubah
Dictionary | {...} | {'nama': 'adi','id':2} | Data untaian yang menyimpan berbagai tipe data berupa pasangan penunjuk dan nilai

_Contoh_ : 

`````python
#tipe data Boolean
print(True)

#tipe data String
print("Ayo belajar Python")
print('Belajar Python Sangat Mudah')

#tipe data Integer
print(20)

#tipe data Float
print(3.14)

#tipe data Hexadecimal
print(9a)

#tipe data Complex
print(5j)

#tipe data List
print([1,2,3,4,5])
print(["satu", "dua", "tiga"])

#tipe data Tuple
print((1,2,3,4,5))
print(("satu", "dua", "tiga"))

#tipe data Dictionary
print({"nama":"Budi", 'umur':20})
#tipe data Dictionary dimasukan ke dalam variabel biodata
biodata = {"nama":"Andi", 'umur':21} #proses inisialisasi variabel biodata
print(biodata) #proses pencetakan variabel biodata yang berisi tipe data Dictionary
print(type(biodata)) #fungsi untuk mengecek jenis tipe data. akan tampil <class 'dict'> yang berarti dict adalah tipe data dictionary
``````

## - Konversi Tipe Data

Meskipun Python telah otomatis mendeteksi tipe data yang tersimpan dalam variabel, tapi ada kalanya kita perlu melakukan konversi tipe data.

Misalkan, pada contoh berikut ini:

`````python
a = 10
b = 2
c = a / b

print(c) #output: 5.0
`````

Kenapa outputnya berupa `float`? Hal ini dikarenakan nilai pengembalian dari operasi pembagian pada Python pasti berupa floating point. Terkadang, spesifikasi program meminta kita untuk mengubahnya menjadi bilangan bulat (integer). Caranya adalah dengan melakukan _type conversion_, seperti pada perbaikan kode di bawah ini:

`````python
a = 10
b = 2
c = int(a / b)

print(c) #output: 5
`````

#### > Fungsi-fungsi untuk mengubah tipe data:

* `int()` untuk mengubah menjadi integer;
* `long()` untuk mengubah menjadi integer panjang;
* `float()` untuk mengubah menjadi float;
* `bool()` untuk mengubah menjadi boolean;
* `chr()` untuk mengubah menjadi karakter;
* `str()` untuk mengubah menjadi string.
* `bin()` untuk mengubah menjadi bilangan Biner.
* `hex()` untuk mengubah menjadi bilangan Heksadesimal.
* `oct()` untuk mengubah menjadi bilangan okta.

# 1.3 Input dan Output 

Input adalah masukan yang kita berikan ke program. Program akan memprosesnya dan menampilkan hasil outputnya. Input, proses, dan output adalah inti dari semua program komputer.

## - Cara Mengambil Input dari keyboard 

Python sudah menyediakan fungsi `input()` untuk mengambil inputan dari user.
 
_Contoh_ : 

`````python
nama_variabel = input("Masukan nilai : ")
`````
Artinya, nilai yang diberikan oleh user akan disimpan ke dalam `nama_variabel`. Namun, nilai yang disimpan tersebut secara 'default' adalah bertipe data string (`str`). Apabila kita membutuhkan nilai input yang bertipe data `int`, `float`, atau tipe data selain string, maka kita hanya tinggal melakukan _type conversion_ sesuai tipe data yang kita inginkan. Contoh:

`````python
input_integer = int(input("Masukan nilai : "))
input_float = float(input("Masukkan nilai: "))
`````

## - Cara menampilkan output 

Seperti yang kita sudah ketahui pada contoh-contoh sebelumnya. Untuk menampilkan output teks, kita menggunakan fungsi `print()`. 

`````python
variabel = "ini string"
ini_interger = 69
print(variabel)
print(ini_interger)
`````
dan akan menghasilkan output 

![image](https://user-images.githubusercontent.com/87255839/194986248-a44668bb-689a-4a61-a7f2-9606366406cf.png)

#### > Output dengan format 

Dalam python terdapat berbagai format untuk menampilkan output 

`````python
nama = "Bagus Cahyo"

print("Halo aku,", nama)
print("Halo aku, {} salam kenal".format(nama))
print("Halo aku, %s" % nama) 

# menuliskan integer dan float dalam format 

umur = 30
berat_badan = 79.59

print("Halo aku, %s umurku %d dan berat badanku % kg" % (nama,umur,berat_badan))
`````

Fungsi `format()` akan menggabungkan isi variabel dengan teks. Tanda `{}` akan otomatis diganti sesuai dengan nilai yang kita inputkan ke variabel nama. Penggabungan teks dan variabel cara lama menggunakan simbol persen `%`. Tanda `%s` untuk tipe data teks, `%d` untuk angka (desimal), dan `%f` untuk bilangan pecahan (format ini mengikuti C style).

# 1.4 Operator

Operator merupakan simbol-simbol yang digunakan untuk melakukan operasi tertentu.

Ada enam jenis operator dalam pemrograman yang wajib diketahui:

1. Operator Aritmatika
2. Operator Pembanding/Relasi
3. Operator Penugasan
4. Opeartor Logika
5. Operator Bitwise
6. Operator Ternary

## 1. Aritmatika

Operator aritmatika termasuk dalam operator yang paling sering digunakan dalam pemrograman. 

Operator | Contoh | Penjelasan
-- | -- | --
Penjumlahan `+` | 1 + 3 = 4 | Menjumlahkan nilai dari masing-masing operan atau bilangan
Pengurangan `-` | 4 - 1 = 3 | Mengurangi nilai operan di sebelah kiri menggunakan operan di sebelah kanan
Perkalian `*` | 2 * 4 = 8 | Mengalikan operan/bilangan
Pembagian `/` | 10 / 5 = 2 | Untuk membagi operan di sebelah kiri menggunakan operan di sebelah kanan
Sisa Bagi `%` | 11 % 2 = 1 | Mendapatkan sisa pembagian dari operan di sebelah kiri operator ketika dibagi oleh operan di sebelah kanan
Pangkat `**` | 8 ** 2 = 64 | Memangkatkan operan disebelah kiri operator dengan operan di sebelah kanan operator
Pembagian Floor `//` | 10 // 3 = 3 | Sama seperti pembagian. Hanya saja hasilnya dibulatkan ke bawah.

_Contoh_ : 

`````python
a, b = 10, 3

print(a, '+', b, '=', a + b)
print(a, '-', b, '=', a - b)
print(a, '*', b, '=', a * b)
print(a, '/', b, '=', a / b)
print(a, '%', b, '=', a % b)
print(a, '**', b, '=', a ** b)
print(a, '//', b, '=', a //b)
`````
menghasilkan output : 

![image](https://user-images.githubusercontent.com/87255839/195044544-8db05363-31b8-478c-a65c-a27fd4a898ec.png)

### >> Ketetapan Matematika 

Ketetapan matematika merupakan method yang digunakan untuk mendeklarasikan parameter asli dari nilai eksak matematika.

Contoh ketetapan matematika adalah 𝜋, 𝑒, 𝜏, 𝑠𝑖𝑛, 𝑐𝑜𝑠,𝑡𝑎𝑛

Method matematika harus di import terlebih dahulu ke console Python. Yakni dengan syntac import math

Ketetapan | Syntax 
-- | -- | 
𝜋 | math.pi 
𝑒 | math.e 
𝜏 | math.tau  
𝑠𝑖𝑛 | math.sin() 
𝑐𝑜𝑛 | math.cos()
𝑡𝑎𝑛 | math.tan()

_Contoh_ : 

`````python
import math 

print(math.pi)
print(math.e)
print(math.tau)
print(math.sin(math.pi))
print(math.tan(math.pi))
print(math.cos(math.pi))
`````
menghasilkan output : 

![image](https://user-images.githubusercontent.com/87255839/195068420-696b9545-90b1-41f0-81a3-5a3afe2ebdf2.png)


## 2. Penugasan

Seperti namanya, operator ini digunakan untuk memberikan tugas pada variabel.

Operator | Contoh | Penjelasan
-- | -- | --
Sama dengan `=` | a = 1 | Memberikan nilai di kanan ke dalam variabel yang berada di sebelah kiri.
Tambah sama dengan `+=` | a += 2 | Memberikan nilai variabel dengan nilai variabel itu sendiri ditambah dengan nilai di sebelah kanan.
Kurang sama dengan `-=` | a -= 2 | Memberikan nilai variabel dengan nilai variabel itu sendiri dikurangi dengan nilai di sebelah kanan.
Kali sama dengan `*=` | a *= 2 | Memberikan nilai variabel dengan nilai variabel itu sendiri dikali dengan nilai di sebelah kanan.
Bagi sama dengan `/=` | a /= 4 | Memberikan nilai variabel dengan nilai variabel itu sendiri dibagi dengan nilai di sebelah kanan.
Sisa bagi sama dengan `%=` | a %= 3 | Memberikan nilai variabel dengan nilai variabel itu sendiri dibagi dengan nilai di sebelah kanan. Yang diambil nantinya adalah sisa baginya.
Pangkat sama dengan `**=` | a **= 3 | Memberikan nilai variabel dengan nilai variabel itu sendiri dipangkatkan dengan nilai di sebelah kanan.
Pembagian bulat sama dengan `//=` | a //= 3 | Membagi bulat operan sebelah kiri operator dengan operan sebelah kanan operator kemudian hasilnya diisikan ke operan sebelah kiri.

_Contoh_ : 

`````python
# penugasan pertama
a = 10
print('a = 10 -> ', a)

a += 5
print('a += 5 -> ', a)

a -= 3
print('a -= 3 -> ', a)

a *= 6
print('a *= 6 -> ', a)

a /= 8
print('a /= 8 -> ', a)

# karena a jadi float, kita ubah lagi menjadi integer
a = int(a)

a %= 9
print('a %= 9 -> ', a)

a //= 6
print('a //= 6 -> ', a)

a **= 1
print('a **= 1 -> ', a)
`````
menghasilkan output : 

![image](https://user-images.githubusercontent.com/87255839/195044705-01a75c5c-58e5-4f12-824d-4a66e476806d.png)

## 3. Perbandingan 

Operator perbandingan (comparison operators) digunakan untuk membandingkan suatu nilai dari masing-masing operan.

Operator | Contoh | Penjelasan
-- | -- | --
Sama dengan `==` | 1 == 1 | bernilai True Jika masing-masing operan memiliki nilai yang sama, maka kondisi bernilai benar atau True.
Tidak sama dengan `!=` | 2 != 2 | bernilai False Akan menghasilkan nilai kebalikan dari kondisi sebenarnya.
Tidak sama dengan `<>` | 2 <> 2 | bernilai False Akan menghasilkan nilai kebalikan dari kondisi sebenarnya.
Lebih besar dari `>` | 5 > 3 | bernilai True Jika nilai operan kiri lebih besar dari nilai operan kanan, maka kondisi menjadi benar.
Lebih kecil dari `<` | 5 < 3 | bernilai True Jika nilai operan kiri lebih kecil dari nilai operan kanan, maka kondisi menjadi benar.
Lebih besar atau sama dengan `>=` | 5 >= 3 | bernilai True Jika nilai operan kiri lebih besar dari nilai operan kanan, atau sama, maka kondisi menjadi benar.
Lebih kecil atau sama dengan `<=` | 5 <= 3 | bernilai True Jika nilai operan kiri lebih kecil dari nilai operan kanan, atau sama, maka kondisi menjadi benar.

_Contoh_ : 

`````python
a, b = 5, 10

print(a, '>', b, '=', a > b)
print(a, '<', b, '=', a < b)
print(a, '==', b, '=', a == b)
print(a, '!=', b, '=', a != b)
print(a, '>=', b, '=', a >= b)
print(a, '<=', b, '=', a <= b)
`````
menghasilkan output : 

![image](https://user-images.githubusercontent.com/87255839/195044837-33abae21-5a75-4089-ac3f-1d552ae4af93.png)

# 4. Logika

Operator logika adalah operator yang sangat penting. Operator ini sangat berkaitan erat dengan operator perbandingan. Dan kedua-duanya juga mengembalikan nilai dengan tipe data yang sama yaitu boolean. 

Simbol | Tugas | Contoh
-- | -- | --
`and` | Mengembalikan True jika dua statement sama-sama benar | `True and True`
`or` | Mengembalikan True jika salah satu statement bernilai benar | `2 > 5 or 1 < 3`
`not` | Menegasikan hasil. True menjadi False dan sebaliknya | `not(1 > 5)`

_Contoh_ : 

`````python
print(True and True)
print(1 + 2 == 3 and True)
print('----')
print(False or 1 > 5)
print(False or 5 > 2)
print('----')
print(not(1 > 5))
print(not(1 < 5))
`````
menghasilkan output :

![image](https://user-images.githubusercontent.com/87255839/195052809-e530bedd-3663-4cee-b6c7-6c327c3a3f25.png)

## 5. Keanggotaan 

Python adalah bahasa pemrograman yang terbilang unik, ia memiliki operator khusus atau juga sering dinamakan sebagai operator spesial. Dinamakan spesial karena memang operator ini hanya ada di Python dan tidak ada di bahasa pemrograman lainnya.

Simbol | Tugas
-- | --
`in` | Bernilai True jika suatu nilai ada di dalam sequence
`not in` | Bernilai True jika suatu nilai tidak ada di dalam sequence

_Contoh_ : 

`````python
perusahaan = 'Microsoft'
list_pulau = ['Jawa', 'Sumatra', 'Sulawesi']

# ini adalah dictionary, insyaallah akan kita pelajari
# di pertemuan-pertemuan yang akan datang
mahasiswa = {
  'nama': 'Lendis Fabri',
  'asal': 'Lamongan'
}

print(
  "Apakah 'c' ada di variabel perusahaan?",
  'c' in perusahaan
)
print(
  "Apakah 'z' tidak ada di variabel perusahaan?",
  'c' not in perusahaan
)
print(
  "Apakah 'Madura' ada di variabel list_pulau?",
  'Madura' in perusahaan
)
print(
  "Apakah 'Madura' tidak ada di variabel list_pulau?",
  'Madura' not in perusahaan
)
print(
  "Apakah atribut 'nama' ada di variabel mahasiswa?",
  'nama' in mahasiswa
)
`````

menghasilkan output : 

![image](https://user-images.githubusercontent.com/87255839/195054472-da70704e-5ce6-4039-af9b-2070ee3a4a40.png)

## 6. Identitas

Selain operator keanggotaan, python juga masih memiliki operator spesial lainnya: yaitu operator identitas. Operator ini didefinisikan dengan `is` dan `is not`. Tugasnya adalah untuk mengetahui apakah dua buah variabel memiliki nilai yang sama dan posisi yang sama di dalam memori. Karena tidak semua nilai yang sama memiliki tempat / posisi yang sama di dalam memori.

Simbol | Tugas
-- | --
`is` | Bernilai true jika dua variabel bersifat identik baik dari segi nilai maupun penempatan lokasi di memory
`is not` | Bernilai false jika dua variabel tidak identik baik dari segi nilai maupun penempatan lokasi di memory

`````python
a = 5
b = 5
list_a = [1, 2, 3]
list_b = [1, 2, 3]
nama_a = 'budi'
nama_b = 'budi'

# output True
print('a is b:', a is b)
# output False
print('a is not b:', a is not b)
# output False
print('list_a is list_b:', list_a is list_b)
# output True
print('list_a == list_b:', list_a == list_b)

# output True
print('nama_a is nama_b:', nama_a is nama_b)
# output False
print('nama_a is not nama_b:', nama_a is not nama_b)
`````
menghasilkan output : 

![image](https://user-images.githubusercontent.com/87255839/195055930-e5042423-7ff3-4f8e-8185-8ed11488ecf0.png)

>Kita coba perhatikan output dari kode program di atas. Dari 3 pasang variabel yang kita tes, masing-masing memiliki nilai yang sama.

* Variabel a dan b sama-sama memiliki nilai 5. Dan ketika kita periksa, mereka equal dan identical. Alias interpreter python menaruh nilai dari kedua variabel tersebut pada lokasi yang sama dalam memory.
* Pada pasangan kedua, variabel list_a dan list_b juga memiliki nilai yang sama. Setelah kita tes, ternyata mereka berdua tidak identical meskipun nilai mereka berdua equal. Artinya, interpreter python menaruh nilai dari 2 variabel tersebut pada tempat yang berbeda pada memory.
* Untuk pasangan yang terakhir, variabel nama_a dan nama_b yang bertipe data string, mereka berdua memiliki nilai yang equal dan juga identical.

## 6. Bitwise 

Operator terakhir yang akan kita bahasa dalam pertemuan ini adalah operator bitwise. Operator bitwise adalah operator yang berhubungan dengan angka-angka biner. Angka-angka biner adalah angka yang terdiri dari 0 dan 1. Dan pada hakikatnya hanya ini lah angka yang dipahami oleh mesin. Sebelum kita mulai, kita bisa mengetahui nilai biner dari suatu angka desimal dengan melakukan perintah format() dengan parameter kedua berupa string '08b'. 

Simbol | Nama | Tugas
-- | -- | --
`&` | Bitwise AND | Mengembalikan bit 1 jika dua bit bernilai 1
`\`| Bitwise OR | Mengembalikan bit 1 jika setidaknya salah satu bit bernilai 1
`^` | Bitwise XOR | Mengembalikan bit 1 jika hanya jika satu bit saja yang bernilai 1
`-` | Bitwise NOT | Membalikkan semua bit
`>>` | Bitwise right shift | Menggeser bit ke kanan dengan mendorong salinan digit sebelah kiri dan membiarkan digit sebalah kanan terlepas
`<<` | Bitwise left shift | Menggeser bit ke kiri dengan mendorong digit 0 dan membiarkan bit paling kiri terlepas

Sebelum ke contoh, kita belajar demonstrasi menggunakan Python mode interaktif : 

`````python 
# biner dari angka 0
print(format(0, '08b'))

# biner dari angka 1
print(format(1, '08b'))

# biner dari angka 2
print(format(2, '08b'))

# biner dari angka 37
print(format(37, '08b'))
`````
menghasilkan output : 

![image](https://user-images.githubusercontent.com/87255839/195061602-ed7bf6c1-8969-422d-9c9c-2aa7a70b54c9.png)

dari demonstrasi di atas kita bisa lanjut ke contoh : 

`````python 
a = 1
b = 64

print('a =', a, '=', format(a, '08b'))
print('b =', b, '=', format(b, '08b'), '\n')

print('[and]')
print('a & b =', a & b)
print(format(a, '08b'), '&', format(b, '08b'), '=', format(a & b, '08b'), '\n')

print('[or]')
print('a | b =', a | b)
print(format(a, '08b'), '|', format(b, '08b'), '=', format(a | b, '08b'), '\n')

print('[xor]')
print('a ^ b =', a ^ b)
print(format(a, '08b'), '^', format(b, '08b'), '=', format(a ^ b, '08b'), '\n')

print('[not]')
print('~a ~b =', ~a, ~b)
print('~' + format(a, '08b'), '~' + format(b, '08b'), '=', format(~a, '08b'), format(~b, '08b'), '\n')

print('[shift right]')
print('a >> b =', a >> b)
print(format(a, '08b'), '>>', format(b, '08b'), '=', format(a >> b, '08b'), '\n')

print('[shift left]')
print('b << a =', b << a)
print(format(b, '08b'), '<<', format(a, '08b'), '=', format(b << a, '08b'), '\n')
`````
menghasilkan output :

![image](https://user-images.githubusercontent.com/87255839/195062284-281eadf8-16cc-40d3-a55e-e3feba2de88e.png)

# 1.5 Soal Pemanasan 

Buatlah program menghitung luas dan keliling lingkaran dengan metode input dan menggunakan konsep ketetapan matematika ! 

contoh output : 
```
Masukan Jari-jari lingkaran : 32
Luas lingkaran =  3216 cm persegi
Keliling lingkaran =  201 cm
```

 


 



















 

























 

































