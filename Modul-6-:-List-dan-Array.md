# 1. List

List merupakan salah satu jenis tipe data yang dimiliki oleh python. Berbeda dengan jenis tipe data lainnya, list memungkinkan variabel untuk dapat menampung lebih dari satu data di dalamnya. Selain dapat menampung lebih dari satu data, data-data yang dapat disimpan di dalam variabel list tersebut dapat terdiri dari berbagai jenis tipe data. 

[[https://github.com/fzl-22/ALPRO-SainsData-ITTelkomSurabaya/blob/master/images/Screenshot%20from%202023-01-03%2021-32-36.png]]

Data dalam list dapat digambarkan seperti di atas. Angka dalam kotak adalah elemen-elemen (atau data) yang disimpan oleh list. Untuk mengakses elemen tertentu dalam list, maka setiap elemen memiliki alamat yang disebut dengan `index` yang dimulai dari 0 (dalam positive index). Misalnya, jika kita ingin mengakses index 3, maka kita akan mendapatkan nilai 10. Apabila terdapat $N$ elemen dalam list, maka index akan dimulai dari 0 hingga $N-1$.

## 1.1 Deklarasi List
Untuk mendeklarasikan atau membuat sebuah list dapat dilakukan dengan cara berikut : 
`````Python
NamaList = [data1,data2,data3]
``````
Dapat dilihat di dalam penulisan di atas untuk membuat sebuah list maka dapat dituliskan seperti penulisan variabel biasa tetapi yang membedakan adalah value pada `assigment operation` diawali dengan tanda `[` dan ditutup dengan tanda `]`. Kemudian, di antara tanda `[]` dapat dituliskan data-data yang ingin disimpan di dalam variabel list tersebut.

Berikut contoh kode program deklarasi List : 
`````Python
IniList = [1,"satu",1.5,"satu koma lima",2]
print(IniList)
``````
Output : 
``````
[1, 'satu', 1.5, 'satu koma lima', 2]
``````
Selain mendeklarasikan nilai list dengan cara biasa seperti di atas, ada beberapa metode lain yang dapat digunakan untuk melakukan pemberian data yang ditampung di dalam list. Contoh dari metode tersebut dapat dilihat di kode program di bawah ini : 
``````Python
# Menggunakan Constructor
IniList2 = list((1, 2, 3, 4, 5, 'a', 'b', 'c', 'd'))
print(IniList2)
# menggunakan looping
IniList = [i for i in range(0, 10)]
print(IniList)
IniList = [i for i in "apakabar kalian semua"]
print(IniList)
IniList = [i for i in range(0, 10)]
# ditambahkan if 
IniList = [i for i in range(0, 10) if i % 2 == 0]
print(IniList)
# i dimanipulasi terlebih dahulu
IniList = [i**2 for i in range(0, 10) if i % 2 == 0]
print(IniList)
``````
Output : 
``````
[1, 2, 3, 4, 5, 'a', 'b', 'c', 'd']
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
['a', 'p', 'a', 'k', 'a', 'b', 'a', 'r', ' ', 'k', 'a', 'l', 'i', 'a', 'n', ' ', 's', 'e', 'm', 'u', 'a']
[0, 2, 4, 6, 8]
[0, 4, 16, 36, 64]
``````
## 1.2 Mengakses Data List
List memiliki sifat seperti string yaitu setiap element atau data di dalam list tersebut memiliki identitas berupa index yang dimulai dari 0. Sehingga dengan menggunakan index kita dapat melakukan pengaksesan data list berdasarkan indexnya seperti contoh di bawah ini : 
``````Python
IniList = [1,"satu",1.5,"satu koma lima",2]
print(IniList[0])
print(IniList[1])
print(IniList[2])
print(IniList[3])
print(IniList[4])
print(IniList[5])
``````
Output : 
``````
1
satu
1.5
satu koma lima
2
[1, 'satu']
``````
Selain hanya mengakses satu demi satu, kita juga bisa mengakses beberapa elemen sekaligus dengan menggunakan *list slicing*. List slicing adalah fitur dalam Python yg sering digunakan untuk menampilkan data dari list dalam range tertentu. Formatnya adalah sebagai berikut:

`````Python
arr = [1, 7, 8, 9, 10, 99]

print(arr[<start>:<stop>:<step>]) # akses list mulai dari <start> hingga <stop>, dengan loncatan <step>

# start memiliki nilai default 0
# stop memiliki nilai default index terakhir list
# step memiliki nilai default 1
`````

Dengan format di atas, kita bisa mengakses list seperti di bawah ini:

`````Python
arrInt = [0, 1, 2, 3, 4, 5, 6, 7, 8, 10]

print(arrInt[::]) # mengakses setiap elemen dalam list
print(arrInt[::2]) # mengakses mulai dari index 0 hingga akhir dengan lompatan 2 index
print(arrInt[1:5]) # mengakses setiap elemen dari index 1 hingga index 5
print(arrInt[2:9:3]) # mengakses mulai dari index 2 hingga index 9 dengan lompatan 3 index
print(arrInt[::-1]) # mengakses mulai dari index 0 hingga akhir dengan lompatan 1 index dari belakang
print(arrInt[-2::]) # mengakses mulai dari index 2 dari belakang hingga akhir
`````

List juga dapat diakses dengan menggunakan looping melalui setiap elemennya ataupun indeksnya:
``````Python
IniList = ['a', 'b', 'c', 'd', '1', '2', '3']

for i in IniList: # berdasarkan elemen list
    print(i)

for i in range(len(IniList)): # berdasarkan index
    print(IniList[i])
``````
Output : 
``````
a
b
c
d
1
2
3
``````
Selain dapat menampung data dengan tipe data di atas list juga dapat menampung list lain. Contoh dari penerapannya dapat dilihat pada kode program berikut : 
``````Python
IniList = [[1, 2], ['a', 'b'], [3, [4, 5]]]
print(IniList[0][0])
print(IniList[0][1])
print(IniList[1][0])
print(IniList[1][1])
print(IniList[2][0])
print(IniList[2][1][0])
print(IniList[2][1][1])
``````
Output : 
``````
1
2
a
b
3
4
5
``````
Dapat dilihat pada kode program di atas untuk melakukan pengaksesan data list di dalam list maka diperlukan index tambahan. Dalam hal ini list tersebut baisa disebut list 2,3,hingga n dimensi.

Dengan menggunakan index pula, kita dapat melakukan perubahan data atau melakukan replace terhadap data yang sudah ada dengan data yang baru.
``````Python
IniList = ['a', 'b', 'c', 'd', '1', '2', '3']
print(IniList)
IniList[1] = 2
print(IniList)
``````
Output : 
``````
['a', 'b', 'c', 'd', '1', '2', '3']
['a', 2, 'c', 'd', '1', '2', '3']
``````
Dengan begitu data pada index ke - 1 berubah dari 'b' menjadi 2.
## 1.3 Fungsi dan Method dalam List
List memiliki banyak fungsi atau method yang dapat digunakan untuk melakukan manipulasi terhadap data di dalam list. Berikut merupakan beberapa fungsi yang dimiliki oleh list
|Fungsi|Penulisan|Deskripsi|
|------|---------|---------|
|append|NamaList.append(nilai)|Menambahkan data nilai pada list|
|len|len(NamaList)|Mencari panjang atau banyak data yang dimiliki list|
|sum|sum(NamaList)|Menghitung jumlah dari semua elemen dalam list|
|min|min(NamaList)|Mengembalikan nilai terkecil dalam list|
|max|max(NamaList)|Mengembalikan nilai terbesar dalam list|
|insert|NamaList.insert(index,nilai)|Menambahkan nilai di index yang dipilih|
|remove|NamaList.remove(nilai)|Menghapus nilai tertentu di dalam list|
|pop|NamaList.pop()|Mengapus data terakhir di list|
|extend|NamaList.extend(listLain)|Menambahkan sebuah list ke dalam list|
|clear|NamaList.clear()|Menghapus seluruh data di dalam list|
|index|NamaList.index(value)|Mereturnkan index list dari value|
|count|NamaList.count(value)|Menghitung jumlah munculnya value yang dicari di dalam list|
|sort|NamaList.sort()|Mengurutkan nilai list secara ascending|
|reverse|NamaList.reverse()|Membalik urutan dari list|

Selain fungsi di atas terdapat beberapa fungsi list lain yang mengkombinasikan antara list dan string seperti contoh di bawah ini : 
``````Python
IniList = ['a', 'b', 'c', 'd', '1', '2', '3']
IniList = "-".join(IniList) # menggabungkan list dan membuatnya menjadi string
print(IniList)
IniList = IniList.split('-') # memisahkan string dan menjadikannya list
print(IniList)
``````  
Output : 
``````
a-b-c-d-1-2-3
['a', 'b', 'c', 'd', '1', '2', '3']
``````

# Latihan Soal
Dengan menggunakan fungsi dan method di atas, buatlah sebuah user-defined function bernama `standard_dev(my_list)` yang dapat mengembalikan nilai standar deviasi dari semua elemen dalam list `my_list` yang memiliki sebanyak $N$ data. Nilai $N$ dan elemen-elemen dalam `my_list` berasal dari input user.

Standar deviasi ($\sigma$ ), dinyatakan dalam

$$\displaystyle\sigma=\sqrt{\frac{\sum_{i=0}^{n-1} (x_i - \mu)}{N}}$$

### Input Format
Baris pertama berisi bilangan bulat $N$. Kemudian, dilanjutkan sebanyak $N$ baris yang masing-masing barisnya berisi setiap elemen bilangan bulat dari `my_list`.

### Output Format
Satu baris berisi standar deviasi dari elemen-elemen dalam `my_list`.
<!--

# 2. Array

Selain `list`, Python juga memiliki struktur data serupa yaitu `array`. Struktur data ini dapat diakses dengan cara melakukan import modul NumPy:

`````Python
import numpy as np # import modul numpy dengan alias sebagai np
`````

Apabila modul NumPy tidak ada, install terlebih dahulu di Anaconda Prompt atau terminal dengan mengetikkan:

`````Python
conda install numpy
`````

Walaupun serupa, tentu saja terdapat perbedaan antara Array dan List, yaitu

1. `array` bersifat *homogen* (hanya dapat menyimpan elemen-elemen dengan tipe data yang sama). Sedangkan, `list` bersifat *heterogen* (dapat menyimpan elemen-elemen dengan tipe data yang berbeda).
2. Banyak elemen dalam array bersifat *statis* (tetap). Sedangkan, banyak elemen dalam  `list` bersifat dinamis (dapat diubah-ubah).
3. `array` jauh lebih cepat dan hemat memory daripada `list`. Hal ini dikarenakan modul `numpy` dibangun di atas bahasa C yangmana jauh lebih cepat daripada Python (nanti kita akan buktikan). Alasan lainnya adalah karena elemen-elemen `array` tersimpan dalam memory yang terletak bersebelahan dan bertipe data sama, sehingga lebih cepat dan mudah diakses.
4. `array` memiliki banyak sekali method/fungsi untuk komputasi numerik. Sedangkan, `list` tidak punya. Sebagai informasi, NumPy memiliki kepanjangan 'Numerical Python', yangmana memang secara khusus digunakan untuk memfasilitasi komputasi-komputasi numerik.

## 2.1 Deklarasi Array

Karena bersifat statis dan homogen, maka ukuran dan tipe data dari sebuah `array` harus ditentukan sejak awal dan tidak bisa diubah-ubah lagi. Berikut adalah beberapa cara yang umum untuk mendeklarasikan sebauh `array`.

### 2.1.1 numpy.array

Deklarasi menggunakan `numpy.array` sering digunakan untuk mendeklarasikan array dan sekaligus menginisialisasi nilainya secara manual. 

`````Python
arr = np.array(<iterable>, <datatype>)
`````

Parameter pertama, yaitu `iterable` artinya adalah data apapun yang bisa diiterasikan, contohnya `list` dan `tuple` yang akan menjadi data-data yang disimpan di dalam `array`. Sedangkan, parameter keduanya adalah tipe data dari semua elemen yang disimpan tersebut. Apabila tipe data tidak disebutkan, maka secara default akan menjadi `int`.

`````Python
arrFloat = np.array([10, 3, 7, 8, 90]) # secara default menjadi int
arrInt = np.array([1, 4, 3, 20, 11], float) # array dengan tipe data integer
arrStr = np.array(['Cristiano', 'Mbappe', 'Modric', 'Griezmann'])

print(arrFloat)
print(arrInt)
print(arrStr)
`````

Selain mendeklarasikan secara langsung, `array` juga bisa dideklarasikan dengan menggunakan data yang ada pada `list` atau `tuple`. Contoh:

`````Python
listExample = [1, 2, 3, 4]
tupleExample = (5, 6, 7, 8)

arrayList = np.array(listExample)
arrayTuple = np.array(tupleExample)
`````

### 2.1.2 numpy.arange dan numpy.linspace

Terkadang, ternyata kita membutuhkan ingin menginisiasi nilai array yang memiliki 'pola' dan otomatis dijalankan. Di sinilah `np.arange` dan `np.linspace` beraksi.

**> np.arange**
Method `np.arange` digunakan untuk mendeklarasikan dan menginisialisasi nilai array dengan nilai yang memiliki jarak yang sama dalam interval tertentu. Berikut adalah format penulisannya:

`````Python
arrArange = np.arange(<start>, <stop>, <step>, <dtype>)

# start memiliki nilai default 0
# stop wajib dituliskan
# step memiliki nilai default 1
# dtype memiliki nilai default int
`````

Sebagai contoh, 

`````Python
arrArange1 = np.arange(10)
arrArange2 = np.arange(2, 9)
arrArange3 = np.arange(2, 12, 3)
arrArange4 = np.arange(1, 10, 2, float)

print(arrArange1)
print(arrArange2)
print(arrArange3)
print(arrArange4)
`````

**> np.linspace**
Method ini mirip dengan `np.arange`, namun perbedaannya ada di parameter step-nya. Apabila step pada `np.arange` dideklarasikan secara manual, maka step pada `np.linspace` dibuat secara otomatis berdasarkan 'banyak data yang diinginkan' dari start hingga stop. Semakin banyak data yang diinginkan, maka semakin kecil pula stepnya dan sebaliknya. Perhatikan format berikut:

`````Python
arrLins = np.linspace(<start>, <stop>, <num>, <retstep>, <dtype>)

# start wajib dituliskan
# stop wajib dituliskan
# num memiliki nilai default 50
# retstep memiliki nilai default False
# dtype memiliki nilai default float
`````

Seringkali parameter yang digunakan hanyalah 3 parameter pertama (start, stop, dan num). Sebagai contoh, `np.linspace(0, 5, 5)` akan menginisialisasikan sebanyak 5 data yang berjarak sama dari 0 hingga 5 (yaitu 0.0, 1.25, 2.5, 3.75, 5.0). Parameter retstep (apabila True) akan me-return-kan tidak hanya array-nya, namun juga step dari nilai-nilai dalam array tersebut, yaitu 0.0, 1.25, 2.5, 3.75, 5.0 dan 1.25 sebagai step-nya. Contoh outputnya adalah sebagai berikut:

`````Python
arrLins1 = np.linspace(2, 3)
arrLins2 = np.linspace(2, 3, 5)
arrLins3 = np.linspace(2, 3, 5, dtype=int)
arrLins4 = np.linspace(2, 3, 5, retstep=True)

print(arrLins1) # akan ada sebanyak 50 data berjarak sama dari 2 sampai 3
print(arrLins2) # Output: [2.   2.25 2.5  2.75 3.  ]
print(arrLins3) # Output: [2 2 2 2 3]
print(arrLins4) # Output: (array([2.  , 2.25, 2.5 , 2.75, 3.  ]), 0.25)
`````

### 2.1.3 numpy.zeros dan numpy.ones

Seringkali, kita tidak ingin menginisialisasikan nilai-nilai pada suatu array namun masih tetap ingin mendeklarasikannya terlebih dahulu dengan inisialisasi nilai default (biasanya 0 atau 1). Untuk itu, `np.zeros` dan `np.ones` sering digunakan. Method `np.zeros` akan menginisialisasikan nilai 0 pada kesuluruhan elemen array dengan ukuran tertentu, sedangkan `np.ones` akan menginisialisasikan nilai 1 dengan cara yang sama. Berikut adalah format syntaxnya:

`````Python
arrZero = np.zeros(<shape>, <dtype>)

# shape wajib dituliskan
# dtype memiliki nilai default float
`````

Parameter `shape` mewakili ukuran array yang dibuat, misalnya `np.zeros(9)` akan membuat array `zeros` berukuran 9. Sedangkan, `np.zeros((3, 4))` akan membuat array multidimensi dengan ukuran 3 $\times$ 4, dan seterusnya (array multidimensi akan dibahas pada pertemuan selanjutnya). Berikut adalah contohnya:

`````Python
arrZero1 = np.zeros(5)
arrZero2 = np.zeros(5, dtype=int)
arrZero3 = np.zeros((3, 4))
arrZero4 = np.zeros((3, 4, 5), dtype=int)

print(arrZero1) # Output: [0. 0. 0. 0. 0.]
print(arrZero2) # Output: [0 0 0 0 0]
print(arrZero3)
# Output:
# [[0. 0. 0. 0.]
#  [0. 0. 0. 0.]
#  [0. 0. 0. 0.]]

print(arrZero4)
# Output:
# [[0 0 0 0]
#  [0 0 0 0]
#  [0 0 0 0]]
`````

Method `np.ones` juga digunakan dengan cara yang sama, hanya berbeda nama method dan nilai yang diinisialisasikan ke dalam array (yaitu 1).

### 2.1.4 numpy.empty

Kedua method di atas tidaklah kosong mengingat setiap elemen dalam array memiliki nilai 0 atau 1. Apabila kita ingin mendeklarasikan array yang 'kosong' (walaupun tidaklah kosong secara literal), maka gunakan `np.empty` yangmana memiliki format berikut:

`````Python
arrEmpty = np.empty(<shape>, <dtype>)

# shape wajib dituliskan
# dtype memiliki nilai default float
`````

Contoh:
`````Python
arrEmpty1 = np.empty(5)
arrEmpty2 = np.empty(5, dtype=int)

print(arrEmpty1) # Apakah arraynya memiliki isi?
print(arrEmpty2) # Apakah arraynya memiliki isi?
`````

Hal yang menarik adalah bahwa walaupun namanya `np.empty`, tetapi arraynya tidaklah kosong, seperti pada output di laptop saya (output di laptop kalian kemungkinan besar berbeda).

[[https://github.com/fzl-22/ALPRO-SainsData-ITTelkomSurabaya/blob/master/images/np.empty.png]]

Maksud dari `empty` bukanlah array yang benar-benar kosong tanpa nilai, karena isinya akan otomatis terisi dengan data sampah di memory.  `empty` yang dimaksud adalah 'kosong' dari nilai hasil inisialisasi dari user. Cara deklarasi menggunakan `np.empty` adalah 'good practice' karena lebih cepat dari `np.zeros` dan `np.ones`.

## 2.2 Method dan Fungsi pada NumPy

Keunggulan dari NumPy adalah memiliki banyak atribut dan method sendiri (bukan Built-In Python) yang lebih cepat komputasinya dan siap digunakan. Berikut adalah beberapa contohnya:

`````Python
arr1 = np.array([10, 21, 19, 23, 46, 80, -1, 0, 13])
arr2 = np.array([1, 30, 8, 7, 9, 12, 77, -92, 11])

# Atribut
arr1.ndim # Untuk mengetahui N dimensi dari array
arr1.shape # Untuk mengetahui ukuran array
arr1.size # Untuk mengetahui banyaknya data dalam array
arr1.dtype # Untuk mengetahui tipe data elemen array

# Method
arr1.min() # Mencari nilai minimum dari elemen-elemen pada array
arr1.max() # Mencari nilai maximum dari alemen-elemen pada array
arr1.mean() # Mencari rata-rata dari elemen-elemen pada array
arr1.std() # Mencari standar deviasi dari elemen-elemen pada array
arr1.var() # Mencari varian dari elemen-elemen pada array

# Fungsi (secara element-wise)
result = np.add(arr1, arr2) # array baru dari hasil penjumlahan setiap elemen yang berkorespondensi dari beberapa array
result = np.substract(arr1, arr2) # array baru dari hasil pegurangan setiap elemen yang berkorespondensi dari beberapa array
result = np.multiply(arr1, arr2) # array baru dari hasil perkalian setiap elemen yang berkorespondensi dari beberapa array
result = np.divide(arr1, arr2) # array baru dari hasil pembagian setiap elemen yang berkorespondensi dari beberapa array
result = np.mod(arr1, arr2) # array baru dari hasil modulo setiap elemen yang berkorespondensi dari beberapa array
`````

## 2.3 Cara Mengakses Elemen pada Array

Data pada `array` dapat diakses dengan cara yang sama sebagaimana halnya `list`.
-->