Welcome to pengenalan algoritma searching!!

Apa itu algoritma?
Sederhananya,Algoritma adalah sekumpulan instruksi untuk menyelesaikan sekumpulan tugas tertentu.

![image](https://github.com/chelseawzz/alstrukdat_searching1/assets/145815067/f97b0215-695c-45bc-9df3-f01971effe69)

Algoritma Pencarian (Searching Algorithms)
Bertujuan untuk mencari atau menemukan sebuah nilai atau data tertentu dari 
sekumpulan data yang bisa berbentuk list, array, ataupun bentuk lainnya.
Algoritma Searching terbagi atas 2:
1.	Linear Search atau Simple Search
2.	Binary Search

A.	Linear Search atau Simple Search
Merupakan pencarian yang sederhana dimana akan diperiksa setiap elemen dalam kumpulan 
data satu per satu hingga elemen yang dicari ditemukan.

Simple search (problem ) example:

<img width="298" alt="Screenshot 2024-03-06 144412" src="https://github.com/chelseawzz/alstrukdat_searching1/assets/145815067/38e3d5ef-0361-4546-bf26-362c2f968a7e">

dimana kalian harus menebak angka yang dimaksud.
Untuk setiap tebakan akan diberi tahu clue jika angka yang diberikan terlalu kecil atau besar.

Solusi dari kasus ini adalah :
Misalkan kalian akan menjawab angka 1.
Dan apabila angka 1 terlalu kecil maka akan diberikan clue terlalu kecil, 
sehingga akan dieliminasi 1 angka yaitu angka 1 dan tersisa 99 angka lagi.
Proses menebak angka ini akan berulang sampai kalian menemukan angka tebakannya.
Tentu cara ini tidak efektif karena jika angka tebakannya adalah 99 
maka kemungkinan terburuknya kalian harus menebak sebanyak 99x.

