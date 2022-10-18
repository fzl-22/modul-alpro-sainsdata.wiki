# Daftar Isi
* Definisi Percabangan
* Percabangan dalam Bahasa Python

# Definisi Percabangan
Percabangan merupakan _control flow_ yang digunakan untuk menentukan keputusan. Dengan menggunakan percabangan, maka program dapat menjadi lebih 'pintar' karena dapat membuat keputusan berdasarkan kondisi yang diberikan. Agar dapat lebih mudah dipahami, berikut adalah contoh percabangan di dunia nyata:

````````
Jika (nilai siswa lebih dari 80), maka [siswa lulus].
Jika (nilai siswa lebih dari 70 dan kurang dari atau sama dengan 80), maka [siswa perlu remed].
Selain itu, [siswa tidak lulus].
````````

Kata-kata di dalam tanda kurung (...) menandakan kondisi yang harus dipenuhi untuk agar perintah dalam tanda kurung siku [...] dapat dieksekusi. Dalam notasi _flowchart_, percabangan di atas dapat digambarkan seperti di bawah ini:

![Blank diagram](https://user-images.githubusercontent.com/96810584/196404482-875da77c-a62e-434f-9bab-05900ed9f3ee.png)

# Percabangan dalam Bahasa Python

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

## Percabangan 'If' (_Single Alternative Selection_)

## Percabangan 'If-Else' (_Double Alternative Selection_)

## Percabangan 'If-Elif-Else' (_Multiple Alternative Selection_)