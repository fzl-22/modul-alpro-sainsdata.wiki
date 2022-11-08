# Daftar Isi
* Definisi Perulangan 
* Statement For 
* Statement While
* Nested Loop 
* Break & Continue

# Definisi Perulangan 

Perualangan dalam bahasa pemrograman berfungsi menyuruh komputer melakukan sesuatu secara berulang-ulang. Terdapat dua jenis perualangan dalam bahasa pemrograman python, yaitu perulangan dengan `for` dan `while`.

`Perulangan for` disebut counted loop (perulangan yang terhitung), 

`perulangan while` disebut uncounted loop (perulangan yang tak terhitung). 

Perbedaannya adalah perulangan for biasanya digunakan untuk mengulangi kode yang sudah diketahui banyak perulangannya. Sementara while untuk perulangan yang memiliki syarat dan tidak tentu berapa banyak perulangannya.

![image](https://user-images.githubusercontent.com/87255839/199229520-fdc4fb60-b260-4f38-848a-0aa32060627b.png)

# Statement For 

`for` **di Python** adalah syntax yang digunakan untuk melakukan perulangan berdasarkan interval yang ditentukan pengguna. Perulangan for pada bahasa pemrograman Python mempunyai kelebihan yang tidak hanya berdasarkan range bilangan, juga termasuk perulangan terhadap item suatu urutan (list atau string).

### Bentuk umum statement for : 

```python
for <iterator> in <sequence_expression>:
    <command_expression>
```

***Contoh Penggunaan Statement For***
```python
for i in range (1,10):
    print(i)
```
pada code diatas akan menghasilkan output seperti berikut : 

![image](https://user-images.githubusercontent.com/87255839/199231427-6be4b49c-eea1-44f5-8ce9-b68dd1296be5.png)

Variabel `i` berfungsi untuk menampung indeks, dan fungsi `range()` berfungsi untuk membuat list dengan range dari 0-10. 

***Perulangan `for` juga bisa digunakan untuk string seperti berikut :****
```python
for i in ("Anaconda"):
    print(i)
```
pada code diatas akan menghasilkan output seperti berikut :

![image](https://user-images.githubusercontent.com/87255839/199232153-a6bdead4-9160-4781-b7a7-7ad58c8c6888.png)

Seperti definisi nya perulangan for dapat digunakan  terhadap item suatu urutan `list` dan `tuple` 

### Contoh penggunaan for untuk list dan tuple : 

```python
data = ['Ayam', 'Angsa','Burung Puyuh', 'Kalkun', 'Bebek']

for i in data:
   print("Saya punya peliharaan", i)
```
pada code diatas akan menghasilkan output seperti berikut :

![image](https://user-images.githubusercontent.com/87255839/199233392-40bde553-37d9-46a4-99c4-f1458891de32.png)

```python
tupleBuah = ('Mangga', 'Jeruk', 'Apel', 'Pepaya')

for buah in tupleBuah:
  print("Saya suka makan", buah)
```
pada code diatas akan menghasilkan output seperti berikut :

![image](https://user-images.githubusercontent.com/87255839/199233844-806ae95d-d1e9-44d4-be86-305cb7e3e0fd.png)

## Contoh penggunaan `Statement For` lainnya : 

```python
angka = 5
for i in range(1, 6):
    print(angka, 'x', i, '=', angka*i)
```
pada code diatas akan menghasilkan output seperti berikut :

![image](https://user-images.githubusercontent.com/87255839/199235239-ed512fef-35b0-4b28-a2c8-8a7a4bb90fb7.png)

# Statement While 

Statement while sangat berkaitan dengan variabel boolean, atau logical statement. Karena penentuan kapan suatu blok kode akan diulang-ulang ditinjau dari `True` or `False` dari suatu pernyataan logika.

Sehingga jika suatu kondisi itu selalu benar, maka perulangannya pun akan selalu di eksekusi.

### Bentuk umum statement While : 

```python
while <kondisi>:
  # blok kode yang akan diulang-ulang
```

***Contoh Penggunaan Statement While***
```python
while (1 + 2 == 3):
  print('Halo dunia!')
```

Jika kalian menjalankan kode diatas maka program akan menjalankan perintah print('Halo dunia!') secara terus-menerus.

Kita bisa memaksanya berhenti dengan menekan tombol Ctr + C jika menggunakan CLI, atau dengan cara menekan tombol stop jika menggunakan IDE atau sejenisnya.

### Kenapa perulangan di atas dieksekusi terus menerus?

Karena kita memerintahkan komputer untuk menulis “Hello World” selama satu ditambah dua sama dengan tiga.

Pertanyaannya: apakah satu ditambah dua sama dengan tiga terus-menerus atau tidak?

Jawabannya iya! Oleh karena itu sistem melakukan iterasi tak terbatas.

### Lalu bagaimana caranya agar kita bisa memberhentikan perulangan while?

Caranya gampang, kita buat kondisinya bersifat dinamis (alias bisa berubah-ubah).

Di dalam contoh berikut, kita akan menampilkan angka 1 sampai dengan angka 5 menggunakan perulangan while.

```python
i = 1

while i <= 5:
  print(i)
  i += 1
```
pada code diatas akan menghasilkan output seperti berikut :

![image](https://user-images.githubusercontent.com/87255839/199237837-80f732e5-2a85-4422-bc82-e1d3526de71f.png)

Pada kode program di atas, kita menginstruksikan sistem untuk:

Melakukan perulangan selama variabel `i` kurang dari atau sama dengan 5. Setiap kali iterasi, sistem akan menampilkan nilai dari `i`. Dan yang terakhir, pada setiap iterasi, sistem akan menambahkan nilai `i` dengan angka 1.

Kalian bisa memodifikasi kode program di atas misalkan untuk:

* menampilkan angka kelipatan 3 dari 1 sampai 100
```python
i = 3
while i < 100:
  print(i)
  i = i + 3
```
* dan sebagainya

## Contoh penggunaan `Statement For` lainnya :
```python
a = int(input('Masukkan bilangan ganjil lebih dari 50: '))

while a % 2 != 1 or a <= 50:
  a = int(input('Salah, masukkan lagi: '))

print('Benar')
```
### atau
```python
number = 23
running = True
while running:
    guess = int(input('Enter an integer : '))
    if guess == number:
        print('Congratulations, you guessed it.')
        # this causes the while loop to stop
        running = False
    elif guess < number:
        print('No, it is a little higher than that.')
    else:
        print('No, it is a little lower than that.')
else:
    print('The while loop is over.')
    # Do anything else you want to do here
print('Done')
```

# Nested Loop

Nested loops merupakan perulangan di dalam perulangan. 
Nested loop dapat menggunakan while, for, maupun kombinasi keduanya

***Contoh Penggunaan Nested Loop***

```python
for baris in range(5):
  for kolom in range(6):
    print('o', end = ' ')
  else:
    print('')
```
pada code diatas akan menghasilkan output seperti berikut :

![image](https://user-images.githubusercontent.com/87255839/199244010-b5daca8f-ccf6-4ada-abd9-de05bc3a3887.png)
```python
string = ""
bar = 1

x = int(input("Masukkan angka :"))

# Looping Baris
while bar <= x:
	kol = bar

	# Looping Kolom
	while kol > 0:
		string = string + " * "
		kol = kol - 1
		
	string = string + "\n"
	bar = bar + 1
print (string)
```
pada code diatas akan menghasilkan output seperti berikut :

![image](https://user-images.githubusercontent.com/87255839/199244438-22b25894-abea-4737-8de3-5dd0af947f32.png)

# Break & Continue

## Statement Break 

`Statement break` adalah statement yang digunakan untuk menghentikan (break) perulangan `for` atau `while`. 

`Statement break` memberikan kemampuan baik secara fungsional, efisiensi kode, dan keefektifan dalam menggunakan sumber daya komputasi. 

Penggunaannya dapat dimasukkan dalam conditional statement untuk menghentikan iterasi ketika suatu kondisi terpenuhi.

***Contoh Penggunaan Break***

```python
while True:
    s = input('Enter something : ')
    if s == 'quit':
        break
    print('Length of the string is', len(s))
print('Done')
```
pada code diatas akan menghasilkan output seperti berikut :

![image](https://user-images.githubusercontent.com/87255839/199245529-5da62c4d-eeb1-4f29-9312-b3c28378da69.png)

## Statement Continue

Apabila pada perulangan terdapat suatu kondisi yang menjalankan statement continue maka statement berikut yang berada setelah continue tidak akan dieksekusi pada iterasi tersebut, dan perulangan akan dilanjutkan ke iterasi berikutnya.

***Contoh Penggunaan Continue***

```python
while True:
    s = input('Enter something : ')
    if s == 'quit':
        print('Terima Kasih')
        break
    elif len(s) < 3:
        print('Too small')
        continue
    print('Input Memiliki panjang yang pas')
```
pada code diatas akan menghasilkan output seperti berikut :

![image](https://user-images.githubusercontent.com/87255839/199246809-2ac9393c-6df6-466e-9eef-343d5f466ad5.png)

# Soal Pemanasan (Week 1)

Buatlah program perulangan yang bisa menghasilkan output deret fibonnaci seperti contoh dibawah : 

![image](https://user-images.githubusercontent.com/87255839/199365505-91471d1a-8992-461e-a2a0-3a13f5d75e0a.png)

# Soal Pemanasan 1 (Week 2)

Buatlah sebuah program untuk menentukan apakah suatu bilangan $N$ merupakan bilangan prima atau bilangan bukan prima. Jika $N$ bilangan prima, cetak "bilangan prima". Apabila $N$ bukan prima, maka cetak "bukan bilangan prima".

_Catatan: Gunakan statement break atau continue untuk melakukan optimasi pada program_

# Soal Pemanasan 2 (Week 2)

Anya merupakan anak yang dapat membaca pikiran orang lain dan memiliki rasa penasaran tinggi. Suatu hari, Anya menemukan koper ayahnya yang seorang mata-mata dan berhasil membobol passwordnya (karena Anya bisa membaca pikiran). Di dalam koper tersebut, terdapat sebuah kertas yang berisi satu **kalimat acak** (terdiri dari huruf kecil dan boleh terdapat spasi) sepanjang 30 karakter. Di dalam kalimat acak tersebut, terdapat **pesan rahasia** yang tersembunyi dengan aturan sebagai berikut:

1. Pesan rahasia dibaca dari kiri ke kanan dari kalimat acak
2. Urutan huruf pada pesan rahasia masih tetap (sesuai urutan pesan aslinya).
3. Posisi setiap huruf pada pesan rahasia tidak selalu bersebelahan.

Contoh: Terdapat kalimat acak "akfsadmftu akklce5aqnfftgsjiankrk laart", di dalam kalimat tersebut terdapat pesan rahasia "kamu cantik". Buktinya adalah "a**k**fs**a**d**m**ft**u** akkl**c**e5**a**q**n**ff**t**gsj**i**an**k**rk laart".

Karena Anya hanya bisa membaca kalimat "kamu wibu", tentukan apakah terdapat kalimat "kamu wibu" yang tersimpan secara rahasia di dalam kalimat acak tersebut. Kalimat acak ditentukan oleh user.

_Catatan: Gunakan statement break atau continue untuk melakukan optimasi pada program_

### Input Sample 1
``````
ajduenai ksldk jfhsgeha flkahe
``````

### Output Sample 1
``````
Males ah pengen kacang
``````

### Input Sample 2
``````
skradhm auhjl hwja jihbau dhn
``````

### Output Sample 2
``````
Yee ada pesan rahasianya!
``````













