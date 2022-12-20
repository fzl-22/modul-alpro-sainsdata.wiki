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