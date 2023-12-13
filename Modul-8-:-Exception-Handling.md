# Pengenalan dan Studi Kasus

Kunci dalam membangun algoritma adalah dengan menuliskan detail langkah-langkah yang dilakukan secara hati-hati. Walaupun algoritma telah ditulis dan dapat berjalan, terkadang terdapat suatu kondisi tertentu yang dapat membuat kode program gagal dijalankan atau berhenti di tengah proses eksekusi. Contoh sederhananya adalah adalah seperti kasus berikut:

Kita ingin menampilkan hasil pembagian dari suatu bilangan bulat $N$ dengan setiap bilangan bulat $i$ yang memenuhi $a \leq i < b$ . Untuk menyelesaikan masalah tersebut, kita bisa membuat algoritma berikut:

`````Python
N = int(input("Masukkan N: "))
a = int(input("Masukkan a: "))
b = int(input("Masukkan b: "))

print("\nHasil:")
for i in range(a, b):
	print(f"{N}/{i} =", N/i)
`````

Kode program di atas akan berjalan lancar apabila kita ambil contoh kasus $N=2$, $a=1$, dan $b=10$, yangmana menghasilkan output sebagai berikut:

[[https://github.com/fzl-22/ALPRO-SainsData-ITTelkomSurabaya/blob/master/images/Normal%20Case.png]]

Tapi, bagaimana jika kita mencoba kasus $N=2$, $a=-4$, dan $b=4$? Perhatikan output berikut:

[[https://github.com/fzl-22/ALPRO-SainsData-ITTelkomSurabaya/blob/master/images/ZeroDivisionError.png]]

Pada kasus kedua, terjadi error di tengah berjalannya program (`ZeroDivisionError: division by zero`). Error ini terjadi karena kita 'tidak menyangka' bahwa ada suatu kasus yang tidak terduga (yaitu pembagian oleh 0 -> tidak terdefinisi), yangmana menyebabkan proses interpretasi kode program dihentikan. Kejadian ini dinamakan dengan `Runtime Error`.  Selain error di atas, ada banyak kondisi lain yg menyebabkan error juga, seperti:

- Melakukan casting string non-numerik menjadi float atau integer, contohnya `n = int("SainsData")`
- Mengakses list/array di luar jangkauan index, contohnya `print(myList[i])` padahal `len(myList) < i`.
- Melakukan operasi aritmatika terhadap string dengan integer atau float, contohnya `a = 'c' + 3`.
- dan lain-lain.

Maka dari itu **Exception Handling** diperlukan untuk menangani Runtime Error dengan cara mencegah pemberhentian jalannya program yang dieksekusi. Untuk memberikan gambaran awal, kita akan mencoba melakukan Exception Handling pada kasus pembagian oleh 0 sebelumnya. Perhatikan kode program berikut:

`````Python
N = int(input("Masukkan N: "))
a = int(input("Masukkan a: "))
b = int(input("Masukkan b: "))

print("\nHasil:")
for i in range(a, b):
	try: # <-- Mencoba kode program terlebih dahulu
		print(f"{N}/{i} =", N/i)
	except ZeroDivisionError: # <-- Eksekusi exception jika terjadi ZeroDivisionError
		print("Undefined (pembagian oleh 0 tidak terdefinisi coy!)")
`````

Kode program di atas akan menghasilkan output berikut:

[[https://github.com/fzl-22/ALPRO-SainsData-ITTelkomSurabaya/blob/master/images/WithException.png]]

Dapat dilihat pada saat $i=0$, tidak terjadi error pada program sehingga dapat berjalan dengan baik hingga akhir. Hal ini karena interpreter akan mencoba perintah di dalam statement `try` terlebih dahulu (yaitu perintah yang berpotensi menghasilkan error). Apabila perintah tersebut benar-benar menghasilkan error, maka perintah di dalam statement `try` akan 'dikecualikan', lalu interpreter akan menjalankan perintah yang ada pada statement `except`.

# Exception Handling
## Try Except
`Try Except` merupakan salah satu exception handling yang bertugas untuk menangani `Runtime Error` atau error yang terjadi selama program itu dijalankan. `Try Except` terdiri dari 2 bagian yaitu `Try` dan `Except`.
1. Try, merupakan bagian yang menandakan bahwa blok program yang dimuatnya adalah suatu kode program yang memiliki kemungkinan terjadinya runtime error.
2. Except, merupakan bagian yang menandakan bahwa blok program yang dimuatnya adalah kode program yang akan dijalankan ketika error runtime terjadi pada try.

Try dan Except dapat dituliskan seperti berikut : 
``````Python
try:
  suspicious code
except :
  code yang akan dijalankan ketika error runtime terjadi
``````
Contoh dari penerapan `Try and Except` dapat dilihat pada kode program di bawah ini : 

``````Python
def hitung(a, b):
    try:
        return a / b
    except ArithmeticError:
        print("Pembaginya diperhatikan ya kak :)")

while (True):
    try:
        c = hitung(int(input("Masukkan angka a : ")),
                   int(input("Masukkan angka b : ")))
    except ValueError:
        print("Tipe datanya dilihat lagi kak :)")
    print(c)

``````
Output : 
``````
Masukkan angka a : 3
Masukkan angka b : 0
Pembaginya diperhatikan ya kak :)
None
Masukkan angka a : 1
Masukkan angka b : c
Tipe datanya dilihat lagi kak :)
None
``````
Pada kondisi di atas terdapat tambahan pada bagian `Except` yaitu jenis dari error runtime yang terjadi, menambahkan hal tersebut bertujuan untuk menspesifikkan jenis error runtime yang ditangkap oleh except. Jenis-jenis error runtime sendiri ada beragam seperti yang dituliskan pada tabel di bawah ini : 
|Jenis Error Runtime|Deskripsi|
|-------------------|---------|
|ZeroDivisionError|nilai pembagi adalah 0|
|ValueError|Operasi memungkinkan untuk dilakukan dengan tipe data tersebut namun tidak dengan nilai tersebut|
|TypeError|Operasi tidak memungkinkan dengan tipe data tersebut|
|IOError|Tidak dapat membuka file eksternal|
|NameError|Nama dari element yang dipanggil tidak ada|
|IndexError|Pengaksesan terdapat suatu index list atau array tidak dapat dilakukan|

Berdasarkan tabel di atas kita mengetahui bahwa run time error memiliki banyak jenis, untuk itu kita dapat menggunakan beberapa except pada satu try untuk menangkap beberapa jenis error runtime yang berpotensi terjadi. Contoh dari implementasi dari hal tersebut dapat dilihat pada kode program berikut : 

``````Python
while (True):
    try:
        c = int(input("Masukkan angka A : ")) / \
            int(input("Masukkan angka B : "))
    except ZeroDivisionError:
        print("Pembaginya tolong diperhatikan ya kak <3")
    except ValueError:
        print("Inputnya tolong diperhatikan ya kak <3")
    print(f'nilai C adalah {c}')
``````
Output : 
``````
Masukkan angka A : 1
Masukkan angka B : 2
Nilai c adalah 0.5 
Masukkan angka A : 2
Masukkan angka B : c
Inputnya tolong diperhatikan ya kak <3
Nilai c adalah 0.5
Masukkan angka A : 3
Masukkan angka B : 0
Pembaginya tolong diperhatikan ya kak <3
Nilai c adalah 0.5
``````
Dapat dilihat pada output di atas bahwa pesan error runtime yang dioutputkan dapat disesuaikan dengan error runtime yang terjadi dan program tetap berjalan/tidak berhenti ketika terjadi error. Exception yang dituliskan tidak terbatas 2 tetapi dapat dituliskan sebanyak mungkin. Namun, pada setiap perulangan meskipun terjadi salah pada input, nilai c tetap dikeluarkan dengan nilai bernilai sama seperti sebelum terjadi error. Mungkin bagi beberapa orang hal tersebut kurang enak dilihat, untuk itu pada `Try Except` dapat ditambahkan `Else` yaitu blok program yang akan dieksekusi ketika tidak terjadi error sama sekali. Contoh dari else dapat dilihat pada kode program di bawah : 

``````Python
while (True):
    try:
        c = int(input("Masukkan angka A : ")) / \
            int(input("Masukkan angka B : "))
    except ZeroDivisionError:
        print("Pembaginya tolong diperhatikan ya kak <3")
    except ValueError:
        print("Inputnya tolong diperhatikan ya kak <3")
    else:
        print(f'Nilai c adalah {c}')
``````
Output : 
``````
Masukkan angka A : 1
Masukkan angka B : 0
Pembaginya tolong diperhatikan ya kak <3
Masukkan angka A : 1
Masukkan angka B : c
Inputnya tolong diperhatikan ya kak <3
Masukkan angka A : 1
Masukkan angka B : 2
Nilai c adalah 0.5 
``````
Dapat dilihat output nilai c hanya akan dikeluarkan ketika tidak terjadi error sama sekali, sehingga ouput terlihat lebih rapi 👍🏿 mantap!!!

Jika else hanya terbatas pada kondisi apabila tidak terjadi error sama sekali maka ada satu keyword lagi yang akan selalu dieksekusi apabila kode diijalankan yaitu keyword `finally`. Perhatikan kode di bawah ini:
```python
try:
    result = 10 / 2
except ZeroDivisionError:
    print("Tidak dapat melakukan pembagian dengan nol")
else:
    print("Hasil pembagian:", result)
finally:
    print("Selalu dieksekusi, apakah ada exception atau tidak")
```

Kembali pada tabel jika dilihat terdapat banyak jenis dari error runtime yang terjadi, dengan begitu banyaknya jenis runtime error apakah kita perlu menuliskan semua jenis exception tersebut?🤔 TENTU TIDAK!!!

Kita dapat menuliskan satu exception saja untuk menampung banyak exception seperti contoh pertama. Dengan menggunakan satu exception atau beberapa exception keduanya sama sama hanya akan menangkap error runtime pertama yang muncul. Namun, pada contoh pertama pesan yang dikeluarkan adalah pesan yang kita buat sendiri sehingga bagaimana cara agar pesan yang dikeluarkan menyesuaikan dengan error runtime yang terjadi? perhatikan kode program di bawah ini : 

``````Python
while (True):
    try:
        c = int(input("Masukkan angka A : ")) / \
            int(input("Masukkan angka B : "))
    except Exception as e:
        print(e)
    else:
        print(f"Nilai C adalah {c}")
``````
Output : 
``````
Masukkan angka A : 1
Masukkan angka B : c
invalid literal for int() with base 10: 'c'
Masukkan angka A : 2
Masukkan angka B : 0
division by zero   
Masukkan angka A : 1
Masukkan angka B : 2
Nilai C adalah 0.5
``````
Dapat dilihat di atas bahwa output dari exception akan menyesuaikan dengan error runtime yang terjadi, sehingga kita tidak perlu menuliskan seluruh jenis exception.

Namun, jika ingin menuliskan error secara bersamaan dapat dilakukan seperti kode berikut:
```python
try:
    # Kode yang mungkin menyebabkan exception
    result = int("abc") / 0
except (ValueError, ZeroDivisionError) as e:
    print(f"Exception terjadi: {e}")
```

## Raise
Jika pada `Exception Handling` sebelumnya yaitu Exception yang terjadi adalah kondisi error yang telah ditentukan oleh python, maka bagaimana jika kita ingin membuat kondisi error sesuai dengan kebutuhan kita?🤔 untuk menjawab kebutuhan tersebut maka digunakanlah `Raise`. Dengan menggunakan `raise` kita dapat membuat error runtime kita sendiri. Contoh dari raise dapat dilihat pada kode program berikut : 

``````Python
while (True):
    try:
        umur = int(input("Masukkan umur : "))
        if umur < 0 or umur > 120:
            raise ValueError("Umur tidak valdi")
    except Exception as e:
        print(e)
    else:
        print("Umur tercatat")
``````
Output : 
``````
Masukkan umur : 150
Umur tidak valdi
Masukkan umur : 50
Umur tercatat
``````
Dapat dilihat ketika input melebihi 120 maka akan dioutputkan raise error runtime yang ditentukan.

# Membuat Exception Kustom
Selain menggunakan error yang telah ada, kita dapat membuat error kita sendiri. Kita dapat membuat exception kustom dengan mendefinisikan kelas baru yang mewarisi dari kelas Exception atau kelas exception lainnya. Biasanya, disarankan untuk menggunakan kelas Exception sebagai dasar untuk exception kustom. Adapun untuk membuat error tersebut dapat digunakan dengan cara di bawah ini:
```python
class MyCustomError(Exception):
    def __init__(self, message="Pesan default exception kustom"):
        self.message = message
        super().__init__(self.message)
```


Untuk melakukan implementasi dari custom error tersebut dapat dilakukan dengan cara seperti berikut:
```python
try:
    # Kondisi tertentu yang memerlukan exception
    raise MyCustomError("Ini adalah contoh exception kustom")
except MyCustomError as ce:
    print(f"Exception kustom terjadi: {ce}"
```
Untuk contoh studi kasusnya dapat dilihat pada contoh di bawah ini:
```python
class InvalidInputError(Exception):
    def __init__(self, input_value):
        self.input_value = input_value
        super().__init__(f"Nilai input tidak valid: {input_value}")

def process_input(input_value):
    if not isinstance(input_value, int):
        raise InvalidInputError(input_value)
    return input_value * 2

try:
    result = process_input("bukan angka")
except InvalidInputError as iie:
    print(f"Exception kustom terjadi: {iie}")
```