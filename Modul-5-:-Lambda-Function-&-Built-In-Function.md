# 1. Fungsi Lambda

## 1.1 Pengenalan Fungsi Lambda

Fungsi *lambda* (*lambda function*) merupakan fungsi khusus yang dapat dipanggil tanpa nama. Maka dari itu, fungsi *lambda* juga disebut *anonymous function*. Syntax `lambda` digunakan untuk membuat fungsi *lambda* dengan format sebagai berikut:

`````Python
lambda daftar_parameter_formal : tubuh_fungsi
`````

Pada format di atas, **daftar_parameter_formal** adalah parameter-parameter yang akan diolah oleh fungsi. Sedangkan, **tubuh_fungsi** adalah ekspresi yang di-return-kan oleh fungsi *lambda* berdasarkan parameter yang di-passing sebelumnya. Sedangkan untuk memanggilnya, bungkus masing-masing fungsi lambda dan parameter aktualnya dengan tanda kurung seperti berikut:

`````Python
(lambda x, y : x**y)(2, 3) # jika menggunakan Jupyter Notebook
print((lambda x, y : x**y)(2, 3)) # jika tidak menggunakan Jupyter Notebook
`````

Namun walaupun fungsi *lambda* tidak memiliki nama fungsi, fungsi ini dapat disimpan dalam sebuah variabel sehingga kita bisa memanggil fungsi *lambda* tersebut dengan menggunakan nama variabel yang menyimpannya. Perhatikan format berikut:

`````Python
var = lambda daftar_parameter_formal : tubuh_fungsi # deklarasi fungsi lambda

var(daftar_parameter_aktual) # pemanggilan fungsi lambda
`````

Sebagai contoh perhatikan kode berikut:

`````Python
pangkat = lambda x, y : x**y

pangkat(2,3)
`````

Dapat diperhatikan pada keseluruhan di atas, bahwasanya fungsi *lambda* juga merupakan *user-defined function*. Sebagai bukti, perhatikan contoh berikut:

`````Python
def luasSegitiga(alas, tinggi): # versi fungsi biasa
	return 0.5*alas*tinggi

luasSegitigaLambda = lambda alas, tinggi : 0.5*alas*tinggi # versi fungsi lambda
`````

Walaupun hampir sama dengan fungsi biasa, fungsi *lambda* tentu saja memiliki kelebihan dan kekurangannya sendiri, yaitu:
- **Kelebihan**: penulisannya singkat dan praktis.
- **Kekurangan**: ekspresi tubuh fungsi hanya dapat ditulis dalam satu baris.

## 1.2 Percabangan dalam Fungsi Lambda

Dalam fungsi *lambda*, kita tidak hanya bisa menuliskan operasi matematika sebagai tubuh fungsinya. Kita juga dapat melakukan percabangan, walaupun formatnya sedikit berbeda dan *tricky* daripada menggunakan percabangan biasa tanpa fungsi *lambda*. Perhatikan contoh berikut:

`````Python
var = lambda parameter : ekspresi_1 if kondisi_1 else ekspresi_2 
`````

Contohnya adalah program untuk menentukan kelulusan mahasiswa hanya jika nilainya lebih dari atau sama dengan 75:

`````Python
lulusOrNot = lambda nilai : print("Lulus") if nilai >= 75 else print("Tidak Lulus")

nilaiFaisal = 55
lulusOrNot(nilaiFaisal)
`````

Syntax `elif` tidak di-support dalam fungsi lambda, namun kita bisa mengakalinya dengan menggunakan format berikut:

`````Python
var = lambda parameter : ekspresi_1 if kondisi_2 else (ekspresi_2 if kondisi_2 else ekspresi_3)
`````

Seperti pada contoh pengembangan kelulusan mahasiswa di bawah ini:

`````Python
lulusOrNot = lambda nilai : print("A") if nilai <= 100 and nilai > 80 else (print("B") if nilai <= 80 and nilai > 60 else print("C"))

nilaiFaisal = 67
lulusOrNot(nilaiFaisal)
`````

Mau yang lebih banyak percabangannya? Boleh!

`````Python
lulusOrNot = lambda nilai : print("A") if nilai <= 100 and nilai > 80 else (print("B") if nilai <= 80 and nilai > 60 else (print("C") if nilai <= 60 and nilai > 20 else (print("D" if nilai <= 20 and nilai > 0 else (print("Mending pulang deck!") if nilai == 0 else print("Nilai tidak valid"))))))

nilaiFaisal = 1
lulusOrNot(nilaiFaisal)
`````

Bagaimana dengan *nested conditional*? YNTKTS, mending pake fungsi biasa :). Karena sejatinya *lambda* function digunakan untuk memanfaatkan '*simplicity*'-nya. Apabila proses yang ingin kita lakukan '*tidak simple*', maka lebih baik gunakan fungsi biasa daripada fungsi *lambda*.

# 2. Built-in Function
`Built-in Function` merupakan metode pemograman dengan menggunakan berbagai jenis fungsi yang telah disediakan. Dengan menggunakan `Built-in Function` maka, proses pemograman akan jauh lebih mudah karena programmer hanya perlu memanggil fungsi yang dia perlukan. Fungsi-fungsi di dalam python sangatlah beragam dan pada pertemuan ini, akan dibahas fungsi-fungsi yang sering digunakan dalam manipulasi string dan numerik.

## 2.1 String Function 
Fungsi dalam string seing digunakan untuk melakukan manipulasi string. Terdapat banyak jenis dari fungsi string yang dapat dilihat pada tabel di bawah ini :
|Fungsi|Kegunaan|
|------|--------|
|capitalize()|Mengubah seluruh string menjadi huruf kapital|
|lower()|Mengubah seluruh string menjadi huruf kecil|
|isuper()|Memeriksa apakah seluruh string adalah huruf kapital|
|islower()|Memeriksa apakah seluruh string adalah huruf kecil|
|isalpha()| Memeriksa apakah seluruh string merupakan huruf|
|isalnum()| Memeriksa apakah string terdiri dari huruf dan angka|
|isdecimal()| Memeriksa apakah string terdiri dari angka saja|
|istittle()| Memeriksa apakah string diawali dengan huruf kapital|
|find()| Mencari letak dari sebuah string di dalam string|

``````Python
Kalimat = "Hi Mahasiswa Data Science yang Berbahagia"
print(Kalimat.upper())
print(Kalimat.lower())
print(Kalimat.isuper())
print(Kalimat.islower())
print(Kalimat.isalpha())
print(Kalimat.isalnum())
print(Kalimat.isdecimal())
print(Kalimat.istittle())
print(Kalimat.find("Mahasiswa"))
``````

## 2.2 Numeric Function
Selain fungsi untuk melakukan manipulasi string, pada python juga disediakan fungsi yang digunakan untuk operasi-operasi matematika. Fungsi-fungsi ini dihimpun dalam sebuah library dengan nama `Math` sehingga perlu dilakukan `import library math` terlebih dahulu. Berikut merupakan beberapa fungsi dari numeric function : 
|Fungsi|Kegunaan|
|------|--------|
|max|Mencari angka tertinggi dari sekumpulan angka|
|min|Mencari angka terkecil dari sekumpulan angka|
|sqrt|Mencari akar kuadrat dari sebuah angka|
|pow|Mencari hasil pangkat dari sebuah angka|
|ceil|Mencari pembulatan ke atas dari sebuah float|
|floor|Mencari pembulatan ke bawah dari sebuah float|
|round|Mencari pembulatan dari sebuah floar|

``````Python
import Math

print(max(5,4,3))
print(min(5,4,3))
print(math.sqrt(4))
print(math.pow(2,2))
print(math.ceil(3.5))
print(math.floor(3.5))
print(round(5.1234,2))
``````

# Soal
1. Buat program untuk mencari jumlah dari huruf yang terdapat di dalam sebuah kalimat (kalimat dapat terdiri dari huruf kapital, non-kapital, dan spasi) dengan input kalimat berasal dari user.
   Input :
   ``````
   Halo Dek Kuliah Apa Kerja
   `````` 
   Output : 
   ``````
   Huruf a sejumlah 5 buah
   Huruf d sejumlah 1 buah
   Huruf e sejumlah 2 buah
   Huruf h sejumlah 2 buah
   Huruf i sejumlah 1 buah
   Huruf j sejumlah 1 buah
   Huruf k sejumlah 3 buah
   Huruf l sejumlah 2 buah
   Huruf o sejumlah 1 buah
   Huruf p sejumlah 1 buah
   Huruf r sejumlah 1 buah
   Huruf u sejumlah 1 buah
   ``````
