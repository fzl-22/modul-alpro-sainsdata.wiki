# Daftar isi
* 1.1 Aturan Penulisan Syntax
* 1.2 Variabel dan tipe data
* 1.3 Input dan Output
* 1.4 Operator dalam Python

# 1.1 Aturan Penulisan Syntax 

## - Penulisan Statement Pada Python 

Statement adalah sebuah intruksi atau kalimat perintah yang akan dieksekusi oleh komputer.

_Contoh_ :
`````python
print("Halo dunia")
Nama = "Budi Santoso"
`````

contoh diatas merupakan penulisan statement dalam python yang benar

sebenarnya teman-teman bisa menuliskan statement menjadi satu baris dengan titik koma 

_Contoh_ :
`````python
print("Halo dunia") ; Nama = "Budi Santoso"
`````

tapi menurut beberapa style guide python, tidak dianjurkan menulis lebih dari satu statement dalam satu baris. Karena akan sulit dibaca.

## - Penulisan String pada Python

String adalah teks atau kumpulan dari karakter.

String biasanya dituliskan dengan dibungkus oleh tanda petik `""` 

dalam python string bisa dibungkus menggunakan tanda petik tunggal `''` ataupun tanda petik ganda `""`

_Contoh_ :

`````python
statement = "aku sayang mama"
teks = 'aku sayang papa'
`````
## - Penulisan Case pada python 

Pada syntax python penulisan case sangat berpengaruh, oleh karena itu syntax pynthon disebut **_Case Sensitive_**

Case disini adalah besar kecilnya huruf pada **_variabel_** 

_Contoh_ :

`````python
judul = "Aku suka kamu"
Judul = "Kamu suka dia"
`````

jadi, dengan contoh diatas variabel judul dan Judul itu variabel berbeda 

## - Penulisan Komentar 

Cara penulisan komentar pada python adalah dengan cara menuliskan tulisan dengan awalan tanda pagar `#`

_Contoh_ : 

`````python
#ini contoh menggunakan komentar 
#kalian bisa mengetik apa saja tanpa merusak kode kalian
`````

# 1.2 Variabel dan tipe data

## - Variabel 

Variabel merupakan tempat menyimpan data, sedangkan tipe data adalah jenis data yang terseimpan dalam variabel.

Variabel bersifat mutable, artinya nilainya bisa berubah-ubah.

### > Cara membuat variabel dalam python 

Variabel ditulis dengan format : ````` variabel = <nilai> `````  

`<nilai>` dapat diisi data yang kalian inginkan bisa string, interger, list, dan lain-lain 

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

- Nama variabel boleh diawali menggunakan huruf atau garis bawah `_` 

contoh: `nama, _nama, namaKu, nama_variabel`

- Karakter selanjutnya dapat berupa huruf, garis bawah `_` atau angka, 

contoh: `__nama, n2, nilai1`

- Variabel tidak boleh dimulai dengan angka ataupun symbol 

- Variabel tidak boleh berupa kata kunci yang ada dalam python 

contoh: 
`````python
if, else, while, for, dan masih banyak lagi
`````
## - Tipe Data 

Tipe data adalah suatu media atau memori pada komputer yang digunakan untuk menampung informasi.

Python sendiri mempunyai tipe data yang cukup unik bila kita bandingkan dengan bahasa pemrograman yang lain.

Macam-macam **Tipe Data** dalam python : 
#### > Tipe data angka 

* int (Integer): bilangan bulat, contoh : `32, 22, 12, 10, dsb`.

* float: bilangan pecahan, contoh : `1.3, 4.2, 22.3, dsb`.

_Contoh_ : 

`````python
ini_interger = 69 #tipe int
ini_float = 23.12 #float
ini_eksponen = 3e3 #float 3000.0, huruf e artinya eksponen 10
`````

#### > Tipe data teks 

* Char: Karakter, contoh `'R'`.
* String: Kumpulan karakter, contoh `"aku lagi makan"`.

Penulisan tipe data teks harus diapit dengan tanda petik. Bisa menggunakan petik tunggal `('...')`, ganda `("...")`, dan tiga `('''...''' atau """...""")`.

_Contoh_ : 

`````python
nama = "Ivan"
jenis_kelamin = 'L'
alamat = """ Jl. Suka Karya, No 32. RT Kode, Kelurahan Mawar, Jakarta """
agama = 'islam'

print(nama,jenis_kelamin,alamat,agama)
`````

akan menghasilkan output : 

![image](https://user-images.githubusercontent.com/87255839/194997145-31b1fd4a-a627-4b5d-aa97-4fcc44761a55.png)

#### > Tipe data boolean

Tipe data boolean adalah tipe data yang hanya memiliki dua nilai yaitu `True` dan `False` atau `0` dan `1`.

Dalam penulisan `True` dan `False` awalan harus menggunakan huruf kapital dan **tanpa tanda petik** `''` agar tipe data tidak bernilai string

_Contoh_ : 

`````python
Bergerak  = True 
Gerak = False
`````
**_berikut contoh penggunaan tipe data_**

`````python
# Program bio data penduduk desa X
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

meghasilkan output : 

![image](https://user-images.githubusercontent.com/87255839/195006298-51854f20-254b-47ce-9116-48c9c343d1dd.png)

## - Konversi Tipe Data

Meskipun Python telah otomatis mendeteksi tipe data yang tersimpan dalam variabel, tapi ada kalanya kita perlu melakukan konversi tipe data.

Misalkan, pada contoh berikut ini:

`````python
a = 10
b = 3
c = a / b

print(c) #output: 3
`````

Pembagian nilai `a` dan `b` menghasilkan 3 (integer). Mengapa demikian?

Karena nilai `a` dan `b` bertipe integer, maka hasilnya pun berupa integer.

Bagaimana agar hasilnya ada komanya?

Tentu kita harus merubah tipe variabel `a` dan `b` menjadi bilangan pecahan `(float)` dulu, baru setelah itu dibagi.

`````python
a = 10
b = 3
c = float(a) / float(b) #output: 3.3333333333333335

print(c)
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

Input adalah masukan yang kita berikan ke program.

Program akan memprosesnya dan menampilkan hasil outputnya.

Input, proses, dan output adalah inti dari semua program komputer.

## - Cara Mengambil Input dari keyboard 

Python sudah menyediakan fungsi `input()` dan `raw_input()` untuk mengambil inputan dari keyboard.
 
_Contoh_ : 

`````python
nama_variabel = input("Masukan Teks : ")
`````
Artinya, teks yang kita inputkan dari keyboard akan disimpan ke dalam nama_variabel. 

> Apa perbedaan fungsi input() dengan raw_input()?
Fungsi input() digunakan untuk mengambil data angka. Sedangkan raw_input() untuk mengambil teks.
Pada Python3 cukup menggunakan fungsi input() saja, karena fungsi raw_input() sudah digabungkan di sana.

## - Cara menampilkan output 

Seperti yang kita sudah ketahui pada contoh-contoh sebelumnya.

Untuk menampilkan output teks, kita menggunakan fungsi `print()`. 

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

#menuliskan interger dan float dalam format 

umur = 30
berat_badan = 79.59

print("Halo aku, %s umurku %d dan berat badanku % kg" % (nama,umur,berat_badan))
`````

Fungsi `format()` akan menggabungkan isi variabel dengan teks.

Tanda `{}` akan otomatis diganti sesuai dengan nilai yang kita inputkan ke variabel nama.

Penggabungan teks dan variabel cara lama menggunakan simbol persen `%`

Tanda `%s` untuk tipe data teks, `%d` untuk angka (desimal), dan `%f` untuk bilangan pecahan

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

Opeartor aritmatika termasuk dalam operator yang paling sering digunakan dalam pemrograman. 

Jenis-jenis operator **aritmatika**

| Operator | Simbol |
| ----------- | :---------: |
| Penjumlahan | + |
| Pengurangan | - |
| Perkalian | * |
| Pembagian | / |
| Sisa Bagi | % |
| Pemangkatan | ** |












 

































