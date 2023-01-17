# Pengenalan dan Studi Kasus

Kunci dalam membangun algoritma adalah dengan menuliskan detail langkah-langkah yang dilakukan secara hati-hati. Walaupun algoritma telah ditulis dan dapat berjalan, terkadang terdapat suatu kondisi tertentu yang dapat membuat kode program gagal dijalankan atau berhenti di tengah proses eksekusi. Contoh sederhananya adalah adalah seperti kasus berikut:

Kita ingin menampilkan hasil pembagian dari suatu bilangan bulat $N$ dengan setiap bilangan bulat $i$ yang memenuhi $a \leq i<b$ . Untuk menyelesaikan masalah tersebut, kita bisa membuat algoritma berikut:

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

[[[Screenshot from 2023-01-17 16-16-44.png](https://github.com/fzl-22/ALPRO-SainsData-ITTelkomSurabaya/blob/master/images/ZeroDivisionError.png)]]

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






