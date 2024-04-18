# Antrian Mobil

```python

class Mobil: 
    def __init__(self, no_mobil): 
        self.no_mobil = no_mobil 
        self.next = None 

class MobilQueue: 
    def __init__(self): 
        self.head = None 
        self.tail = None 

    def enqueue(self, no_mobil): 
        mobil_masuk = Mobil(no_mobil) 
        if self.head is None: 
            self.head = mobil_masuk 
            self.tail = mobil_masuk 
        else: 
            self.tail.next = mobil_masuk 
            self.tail = mobil_masuk 

        print("-----------------------------------------") 
        print(f"| Mobil {no_mobil} telah ditambahkan ke dalam antrian. |") 
        print("-----------------------------------------") 

    def dequeue(self): 
        if self.head is None: 
            print("------------------------------------") 
            print("| Antrian kosong. Tidak ada mobil yang dapat dikeluarkan. |") 
            print("------------------------------------") 
        else: 
            removed_mobil = self.head 
            self.head = self.head.next 
            removed_mobil.next = None 
            print("---------------------------------------") 
            print(f"| Mobil {removed_mobil.no_mobil} telah dikeluarkan dari antrian. |") 
            print("---------------------------------------") 

    def display(self): 
        if self.head is None: 
            print("------------------") 
            print("| Antrian kosong. |") 
            print("------------------") 
        else: 
            current_mobil = self.head 
            print("--------------------") 
            print("| Antrian mobil saat ini: |") 
            while current_mobil is not None: 
                print(f"| Mobil {current_mobil.no_mobil} |") 
                current_mobil = current_mobil.next 
            print("-------------------") 

queue = MobilQueue() 

# Menerima perintah dari pengguna 
while True: 
    print("\nMenu:") 
    print("1. Enqueue (Menambahkan mobil baru)") 
    print("2. Dequeue (Mengeluarkan mobil)") 
    print("3. Display (Tampilkan antrian)") 
    print("4. Keluar") 

    choice = input("Masukkan input 1, 2, 3, atau 4: ") 
    if choice == '1': 
        no_mobil = input("Masukkan nomor mobil: ") 
        if no_mobil.isdigit():
            queue.enqueue(no_mobil) 
        else:
            print("------------------------------------")
            print("| Nomor mobil harus berupa angka.")
            print("------------------------------------")
    elif choice == '2': 
        queue.dequeue() 
    elif choice == '3': 
        queue.display() 
    elif choice == '4': 
        print("Terima kasih telah menggunakan layanan antrian mobil.")
        break 
    else: 
        print("-----------------------------------------") 
        print("| Pilihan tidak valid. Silakan pilih kembali. |") 
        print("-----------------------------------------")

```



Penejelasan kode diatas :

kelas Mobil ini dibuat untuk merepresentasikan sebuah mobil dalam sistem antrian.
```python

class Mobil: 
    def __init__(self, no_mobil): 
        self.no_mobil = no_mobil 
        self.next = None 

```
Kelas MobilQueue ini merepresentasikan antrian mobil.
Method enqueue digunakan untuk menambahkan mobil ke dalam antrian. 
Jika antrian kosong, mobil yang ditambahkan akan menjadi kepala dan ekor antrian. 
Jika antrian tidak kosong, mobil baru akan ditambahkan di belakang (ekor) antrian.

Method dequeue digunakan untuk mengeluarkan mobil dari antrian. 
Jika antrian kosong, akan diberikan pesan bahwa tidak ada mobil yang dapat dikeluarkan. 
Jika antrian tidak kosong, mobil yang berada di kepala antrian akan dikeluarkan.
Method display digunakan untuk menampilkan isi antrian mobil. 
Jika antrian kosong, akan diberikan pesan bahwa antrian kosong. 
Jika tidak, nomor mobil dari setiap mobil dalam antrian akan ditampilkan.

```python
class MobilQueue: 
    def __init__(self): 
        self.head = None 
        self.tail = None 

    def enqueue(self, no_mobil): 
        mobil_masuk = Mobil(no_mobil) 
        if self.head is None: 
            self.head = mobil_masuk 
            self.tail = mobil_masuk 
        else: 
            self.tail.next = mobil_masuk 
            self.tail = mobil_masuk 

        print("-----------------------------------------") 
        print(f"| Mobil {no_mobil} telah ditambahkan ke dalam antrian. |") 
        print("-----------------------------------------") 
def dequeue(self): 
        if self.head is None: 
            print("------------------------------------") 
            print("| Antrian kosong. Tidak ada mobil yang dapat dikeluarkan. |") 
            print("------------------------------------") 
        else: 
            removed_mobil = self.head 
            self.head = self.head.next 
            removed_mobil.next = None 
            print("---------------------------------------") 
            print(f"| Mobil {removed_mobil.no_mobil} telah dikeluarkan dari antrian. |") 
            print("---------------------------------------") 

    def display(self): 
        if self.head is None: 
            print("------------------") 
            print("| Antrian kosong. |") 
            print("------------------") 
        else: 
            current_mobil = self.head 
            print("--------------------") 
            print("| Antrian mobil saat ini: |") 
            while current_mobil is not None: 
                print(f"| Mobil {current_mobil.no_mobil} |") 
                current_mobil = current_mobil.next 
            print("-------------------") 

```

Lakukan perulangan atau looping program menampilkan menu untuk pengguna dan menerima input pilihan menu.
Jika pengguna memilih menu 1, program akan meminta nomor mobil baru dan memanggil method enqueue untuk menambahkan mobil ke dalam antrian.
Jika pengguna memilih menu 2, program akan memanggil method dequeue untuk mengeluarkan mobil dari antrian.
Jika pengguna memilih menu 3, program akan memanggil method display untuk menampilkan antrian mobil.
Jika pengguna memilih menu 4, program akan keluar dari loop dan program berakhir.
Jika pengguna memasukkan pilihan yang tidak valid, program akan memberikan pesan kesalahan.


```python

# Menerima perintah dari pengguna 
while True: 
    print("\nMenu:") 
    print("1. Enqueue (Menambahkan mobil baru)") 
    print("2. Dequeue (Mengeluarkan mobil)") 
    print("3. Display (Tampilkan antrian)") 
    print("4. Keluar") 

    choice = input("Masukkan input 1, 2, 3, atau 4: ") 
    if choice == '1': 
        no_mobil = input("Masukkan nomor mobil: ") 
        if no_mobil.isdigit():
            queue.enqueue(no_mobil) 
        else:
            print("------------------------------------")
            print("| Nomor mobil harus berupa angka.")
            print("------------------------------------")
    elif choice == '2': 
        queue.dequeue() 
    elif choice == '3': 
        queue.display() 
    elif choice == '4': 
        print("Terima kasih telah menggunakan layanan antrian mobil.")
        break 
    else: 
        print("-----------------------------------------") 
        print("| Pilihan tidak valid. Silakan pilih kembali. |") 
        print("-----------------------------------------")

```
