# **Welcome to pengenalan Algoritma Searching!!**

### Apa itu Algoritma?

Sederhananya,Algoritma adalah sekumpulan instruksi untuk menyelesaikan sekumpulan tugas tertentu.

![image](https://github.com/chelseawzz/alstrukdat_searching1/assets/145815067/f97b0215-695c-45bc-9df3-f01971effe69)

Contohnya seperti algoritma membuat mie instan pada contoh diatas,terdapat langkah-langkah atau instruksi 
yang harus diikuti dalam pembuatan mie instan.

A. ALGORITMA PENCARIAN (ALGORITHMS SEARCHING)

Bertujuan untuk mencari atau menemukan sebuah nilai atau data tertentu dari 
sekumpulan data yang bisa berbentuk list, array, ataupun bentuk lainnya.

Algoritma Searching terbagi atas 2:
1.	Linear Search atau Simple Search
2.	Binary Search

### Linear Search atau Simple Search
Linear Search merupakan sebuah algoritma pencarian yang melakukan pencarian dengan melakukan pencocokan setiap element dari awal hingga ditemukan element yang dicari. Jika kita ilustrasikan sebuah buku maka dan data adalah halaman yang ingin kita cari, maka Linear Searching adalah metode untuk menemukan halaman tersebut dengan membuka satu persatu halaman buku tersebut.

Simple search (problem ) example:

<img width="298" alt="Screenshot 2024-03-06 144412" src="https://github.com/chelseawzz/alstrukdat_searching1/assets/145815067/38e3d5ef-0361-4546-bf26-362c2f968a7e">

Pada kasus diatas terdiri dari 100 angka random.
Kalian diminta untuk menebak 1 angka yang dimaksud.
Untuk setiap tebakan akan diberi tahu clue jika angka yang diberikan terlalu kecil , besar atau tepat.

Bagiamana cara memecahkannya??

Misalkan kalian akan menjawab angka 1.
Dan apabila angka 1 terlalu kecil maka akan diberikan clue terlalu kecil, 
sehingga akan dieliminasi 1 angka yaitu angka 1 dan tersisa 99 angka lagi.
Proses menebak angka ini akan berulang sampai kalian menemukan angka tebakannya.
Tentu cara ini tidak efektif karena jika angka tebakannya adalah 99 
maka kemungkinan terburuknya kalian harus menebak sebanyak 99x.

Berikut implementasi dari Linear Search:

```python

angka = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
cari = int(input())
ketemu = -1
for i,n in enumerate(angka): #enumarete digunakan mengakses elemen dan index saat bersamaan
    if n == cari:
        ketemu = i
        break

if (ketemu != -1):
    print(f"angka {cari} berada di index {ketemu}")
else:
    print("gak ketemu")

```

### Binary Search
Salah satu solusi untuk mengatasi permasalah diatas adalah menggunakan Binary Search.

Binary search disebut juga pencarian biner atau pencarian bagi dua.
Binary Search adalah suatu algoritma yang dimana inputannya merupakan list yang terurut.
Pada sebuah Kasus angka random 1-100 .Misal kita mulai dari angka 50 yang merupakan nilai tengah.Jika tebakannya terlalu kecil maka kita telah mengeliminasi 50 angka atau setengah dari angka tersebut.

![image](https://github.com/chelseawzz/alstrukdat_searching1/assets/145815067/98efb6f2-8771-446e-bfd3-9b4cbd8eb36f)

Langkah berikutnya adalah kita akan mengeliminasi setengah dari angka yang tersisa yaitu 75.
Dan apabila angka tersebut lebih tinggi dari angka tebakan maka kita hanya mempunyai setengah angka tersisa.

![image](https://github.com/chelseawzz/alstrukdat_searching1/assets/145815067/81407075-59b1-4029-8306-cea07d98b3b8)

Bisa dilihat bahwa menggunakan Binary Search kita hanya membutuhkan 7 step untuk menebak angka random dari 1-100.

![image](https://github.com/chelseawzz/alstrukdat_searching1/assets/145815067/d7f4651a-1601-4203-91a5-2e4ddb8c40fe)

Contoh lainnya adalah : 
Misalkan kita ingin mencari suatu kata dalam kamus yang terdapat 240.000 kata.

Pertanyaannya?

Jika kita menggunakan simple searching berapa banyak kemungkinan terburuk yang terjadi?

Jawabanya adalah 240.000

Kenapa???

Hal ini jika kata yang dicari berada di akhir kamus.

Namun,apa yang terjadi jika kita menggunakan Binary Search??

![image](https://github.com/chelseawzz/alstrukdat_searching1/assets/145815067/9cf3dd2a-1a23-4f56-9165-2e0e2ab1885f)

Ya,hanya 18 Step kemungkinan yang terjadi.
Hal ini dikarenakan kita akan mengelimansi setiap setengah dari angka yang kita tebak.

Konsep Pencarian bisa kita aplikasikan seperti mencari sebuah kata dalam kamus.
Misalnya kata tersebut diawali dengan huruf K.

Langkah 1:
Lakukan pencarian dari halaman 1 kamus tersebut,dimana kita akan membalik halaman satu per satu 
sampai menemukan halaman yang berisi kata dicari.
Namun, yang kita ketahui adalah Huruf K itu pasti berada di bagian tengah kamus sehingga 
pasti kita melakukan pencarian dari tengah kamus.

Berikut implementasi dari Binary Search:

```python

def binary_search(list,item):
    low = 0
    high = len(list)-1
    
    while low <= high :
        mid = (low + high)//2
        guess = list[mid]
        if guess == item:
            return mid
        if guess > item:
            high = mid - 1
        else:
            low = mid + 1
    return None
    
my_list = [1,3,5,7,9]
print(binary_search(my_list,3))
print(binary_search(my_list,-1))

```

**B. RUNNING TIME DAN BIG O NOTATION**

Perbedaan Simple Search dan Binary Search.

![image](https://github.com/chelseawzz/alstrukdat_searching1/assets/145815067/24510c17-eae7-4285-b42c-2e0187e8cf2b)

pada cara yang pertama di mana kita menggunakan simple search,
maka kita butuh untuk melakukan pengecekan satu persatu dengan kata lain kalau kita memiliki 100 elemen 
maka akan membutuhkan 100 kali pengecekan dan bila Terdapat 4 miliar elemen maka akan dibutuhkan 
up to atau sampai dengan 4. miliar pengecekan juga.

Nah, kalau kita menggunakan binary search maka Ketika kita dihadapkan pada 100 item atau 100 elemen itu 
akan membutuhkan paling buruk sebesar 7 Kali pengecekan dan kalau kita dihadapkan pada 4 miliar item 
maka paling banyak Kita akan melakukan 32 kali pengecekan saja.

Atau dengan kata lain simple search menggunakan linear time sedangkan Binary search menggunakan logarithmic time atau log time.

### BIG O NOTATION!

Apa itu Big Notation??

Big notation ini merupakan special notation atau notasi khusus 
yang bisa kita gunakan untuk mendeskripsikan seberapa cepat suatu algoritma.

Misalkan kita mempunyai sebuah list n,dengan menggunakan simple search maka akan dilakukan sebanyak n kali.
Jika ditulikan dalam sebuah operasi maka akan menjadi O(n) atau linear time.

Bagiamana dengan Binary Search?

![image](https://github.com/chelseawzz/alstrukdat_searching1/assets/145815067/93e9c874-6b62-4151-bd7e-d1ed0b7e1cd8)

Binary Search menggunakan notasi log O(n) atau dikenal sebagai logarithmic time.

Big O Notation simple Case!

![image](https://github.com/chelseawzz/alstrukdat_searching1/assets/145815067/3a80fdd3-3f1c-4ff3-aa20-d1db2aa2e0b4)

Misalkan kita mempunyai sebuah persegi berisi 16 kotak.
Pertanyaannya algoritma manakah yang akan kita gunakan untuk membuat grid seperti gambar diatas?

Algoritma 1:
Cara pertama untuk membuat 16 kotak adalah dengan menggambarnya satu per satu.
Jika kita menggunakan Big O notation maka akan diperlukan 16 operasi.
Maka running time dari algoritma ini adalah simple search,atau O(n).

Algoritma 2:
Pada cara ke-2 ini lakukan dengan melipat kertas.
Jika menggunakan Big O notation,melipat kertas 1x berarti telah melakukan 1x operasi.

![image](https://github.com/chelseawzz/alstrukdat_searching1/assets/145815067/55a7cd47-8392-485c-bb18-053b74c1b421)

Selanjutnya coba lakukan hal yang sama yaitu melipat kerrtas lagi dan lagi hingga mendapat grid yang diinginkan.

![image](https://github.com/chelseawzz/alstrukdat_searching1/assets/145815067/7f70dbd3-4d50-43e7-8efb-cbdaf7e49a06)

Pada lipatan ke-4 kita akan mendapat grid yang diinginkan yaitu 16 kotak.Maka running time dari algoritma ke-2 adalah O (log).

![image](https://github.com/chelseawzz/alstrukdat_searching1/assets/145815067/4eed98e1-c512-4dad-8e4f-05efa8feb85b)

![image](https://github.com/chelseawzz/alstrukdat_searching1/assets/145815067/9b25cb46-74be-4677-b559-24e93efc1898)

Nah di sini Andaikata kita butuh untuk menggambarkan 16 boxes lagi di mana kita dihadapkan pada pilihan 5 jenis algoritma semisal saja di sini untuk mengerjakan 10 Operation kita membutuhkan waktu 1 detik atau dengan kata lain di sini di tiap detiknya kita bisa menjalankan 10 operation.

Kalau kita memilih algoritma pertama yang memiliki runtime o (log n) berarti akan dibutuhkan sekitar 4 Operation untuk menggambar 16 boxes karena log dari 16 adalah 4. Nah perlu diingat juga ya di sini lognya di sini menggunakan log basis 2

karena nilai log 16 adalah 4 maka kalau kita translasikan ke sini ya kita akan membutuhkan waktu sekitar 0,4 detik, Kenapa bisa 0,4 detik karena akan terdapat 4 Operation di mana di tiap detiknya kita bisa melakukan 10 Operation.



