# Jawaban Week 3 Lab

## Latihan 1

### Eksperimen 1: Singleton
-HashCode di OrderService: 527939020
-HashCode di UserService: 527939020
-Kesimpulan: Jika hashCode sama, berarti OrderService dan UserService mendapat objek NotificationService yang sama. Ini membuktikan bahwa default scope Bean adalah singleton.

### Eksperimen 2: Dua Implementasi
-Error message: Execution failed for task ':com.example.springdilab.SpringDiLabApplication.main()'.
> Process 'command 'C:\Users\ivanm\.jdks\openjdk-25.0.2\bin\java.exe'' finished with non-zero exit value 1

-Setelah @Primary: Tidak Error

### Eksperimen 3: Tanpa @Service
-Error message: Execution failed for task ':com.example.springdilab.SpringDiLabApplication.main()'. 
Process 'command 'C:\Users\ivanm\.jdks\openjdk-25.0.2\bin\java.exe'' finished with non-zero exit value 1
-Kesimpulan: Tidak bisa dijalankan tanpa menggunaka @Service

### Pertanyaan Refleksi
1. @SpringBootApplication adalah anotasi utama yang menggabungkan:

@Configuration

@EnableAutoConfiguration

@ComponentScan

Saat aplikasi dijalankan, Spring akan:

Membuat ApplicationContext

Melakukan component scanning

Membuat dan mengelola Bean

Melakukan Dependency Injection

Menjalankan embedded server (jika web app)

Intinya, Spring otomatis mengatur konfigurasi dan wiring object tanpa perlu manual setup.
2. Karena prinsip loose coupling dan Dependency Inversion Principle (SOLID).

Dengan menggunakan interface:

Class tidak bergantung pada implementasi tertentu

Mudah mengganti implementasi (Email, SMS, WhatsApp, dll.)

Lebih mudah untuk testing (mocking)

Kode lebih fleksibel dan scalable

Kita bergantung pada abstraction, bukan pada implementation.
3. Tidak perlu.

Spring melakukan:

Component scanning

Otomatis membuat Bean

Dependency Injection

Tanpa Spring, wiring manual akan:

Panjang

Sulit dirawat

Tidak scalable

Rentan error

Spring bertindak sebagai IoC Container yang mengelola semua dependency secara otomatis.
4. Secara default, Spring hanya melakukan scanning pada:

Package tempat main class berada

Sub-package di bawahnya

Jika @Service berada di luar package tersebut:

Class tidak akan discan

Bean tidak dibuat

Akan muncul error seperti NoSuchBeanDefinitionException

Solusinya:

Pindahkan class ke package yang benar
atau

Tambahkan konfigurasi @ComponentScan secara manual

## Latihan 2

### Eksperimen 1: Tabel Perbandingan Profile
| Konfigurasi | Default | Dev | Prod |
|---|---|---|---|
| Port | ___ | ___ | ___ |
| ... | ... | ... | ... |

### Eksperimen 2: Default Value
-...

### Eksperimen 3: Logging Level
-...

### Eksperimen 4: StoreInfoService
-(kode sudah di src/)

### Pertanyaan Refleksi
1....
2....
3....
4....
5....