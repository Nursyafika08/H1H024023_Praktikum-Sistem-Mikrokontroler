# Modul 2 - Pemrograman GPIO

## Identitas
- Nama:Nursyafika
- NIM:H1H024023
- Mata Kuliah:Sistem Mikrokontroler
- Modul: 2 - Pemrograman GPIO

## Deskripsi Singkat
Pada praktikum Modul 2 ini dilakukan pemrograman GPIO pada Arduino Uno menggunakan seven segment dan push button. Praktikum terdiri dari dua percobaan, yaitu Percobaan 2A untuk menampilkan karakter heksadesimal 0 sampai F secara berurutan pada seven segment, serta Percobaan 2B untuk menampilkan counter yang berubah setiap kali push button ditekan.

## Alat dan Bahan
- Arduino Uno
- Seven segment
- Breadboard
- Resistor 220 ohm
- Push button
- Kabel jumper
- Laptop/PC dengan Arduino IDE

## Konfigurasi Pin
### Seven Segment
- a → 7
- b → 6
- c → 5
- d → 11
- e → 10
- f → 8
- g → 9
- dp → 4

### Push Button
- button → 2

# Percobaan 2A - Seven Segment Counter Otomatis
## Tujuan
Menampilkan karakter heksadesimal 0 sampai F secara berurutan pada seven segment menggunakan Arduino Uno.

## Source Code
```cpp
#include <Arduino.h>
// Mapping pin segment: a  b  c  d   e   f  g  dp
const int segmentPins[8] = {7, 6, 5, 11, 10, 8, 9, 4};

// Pola hex 0-F (1=ON, 0=OFF) untuk Common Cathode
// Urutan: {a, b, c, d, e, f, g, dp}
byte digitPattern[16][8] = {
  {1,1,1,1,1,1,0,0}, // 0
  {0,1,1,0,0,0,0,0}, // 1
  {1,1,0,1,1,0,1,0}, // 2
  {1,1,1,1,0,0,1,0}, // 3
  {0,1,1,0,0,1,1,0}, // 4
  {1,0,1,1,0,1,1,0}, // 5
  {1,0,1,1,1,1,1,0}, // 6
  {1,1,1,0,0,0,0,0}, // 7
  {1,1,1,1,1,1,1,0}, // 8
  {1,1,1,1,0,1,1,0}, // 9
  {1,1,1,0,1,1,1,0}, // A
  {0,0,1,1,1,1,1,0}, // b
  {1,0,0,1,1,1,0,0}, // C
  {0,1,1,1,1,0,1,0}, // d
  {1,0,0,1,1,1,1,0}, // E
  {1,0,0,0,1,1,1,0}  // F
};

void setup() {
  for(int i = 0; i < 8; i++) {
    pinMode(segmentPins[i], OUTPUT);
  }
}

void loop() {
  for(int i = 0; i < 16; i++) {
    displayDigit(i);
    delay(1000); // Ganti angka tiap 1 detik
  }
}

void displayDigit(int num) {
  for(int i = 0; i < 8; i++) {
    digitalWrite(segmentPins[i], digitPattern[num][i]);
  }
}

##Penjelasan Kode
segmentPins[8] digunakan untuk menyimpan susunan pin Arduino yang terhubung ke segmen seven segment.
digitPattern[16][8] digunakan untuk menyimpan pola karakter 0 sampai F.
Fungsi setup() mengatur semua pin seven segment sebagai output.
Fungsi loop() menjalankan perulangan dari 0 sampai 15 untuk menampilkan seluruh karakter heksadesimal.
Fungsi displayDigit(int num) digunakan untuk menyalakan segmen sesuai pola karakter yang dipilih.

Hasil Percobaan
Pada percobaan ini, seven segment berhasil menampilkan karakter heksadesimal 0 sampai F secara berurutan. Setiap karakter ditampilkan selama 1 detik, kemudian berganti ke karakter berikutnya dan berulang kembali dari awal.

Jawaban Pertanyaan Praktikum 2A

1. Gambarkan rangkaian schematic yang digunakan pada percobaan

![Skema Percobaan 2A](dokumentasi/skema2A.jpg)

2. Apa yang terjadi jika nilai num lebih dari 15
Jika nilai num lebih dari 15, maka program akan mencoba mengakses indeks array di luar batas data yang tersedia. Hal ini dapat menyebabkan tampilan menjadi salah atau program berjalan tidak sesuai harapan.
3. Apakah program ini menggunakan common cathode atau common anodeProgram ini menggunakan logika common cathode, karena nilai 1 pada array berarti segmen menyala dan nilai 0 berarti segmen mati.

4. Modifikasi program agar tampilan berjalan dari F ke 0
Contoh modifikasi:

void loop() {
  for(int i = 15; i >= 0; i--) {
    displayDigit(i);
    delay(1000);
  }
}


---

Percobaan 2B - Counter dengan Push Button
Tujuan :
Mengendalikan perubahan nilai counter pada seven segment menggunakan push button sebagai input digital.

Source Code
#include <Arduino.h>

// mapping pin: a b c d e f g dp
const int segmentPins[8] = {7, 6, 5, 10, 11, 8, 9, 4};

const int buttonPin = 2;

int counter = 0;
bool lastButtonState = HIGH;

// Pola Hex
byte hexPatterns[16][7] = {
  {1,1,1,1,1,1,0}, // 0
  {0,1,1,0,0,0,0}, // 1
  {1,1,0,1,1,0,1}, // 2
  {1,1,1,1,0,0,1}, // 3
  {0,1,1,0,0,1,1}, // 4
  {1,0,1,1,0,1,1}, // 5
  {1,0,1,1,1,1,1}, // 6
  {1,1,1,0,0,0,0}, // 7
  {1,1,1,1,1,1,1}, // 8
  {1,1,1,1,0,1,1}, // 9
  {1,1,1,0,1,1,1}, // A
  {0,0,1,1,1,1,1}, // b
  {1,0,0,1,1,1,0}, // C
  {0,1,1,1,1,0,1}, // d
  {1,0,0,1,1,1,1}, // E
  {1,0,0,0,1,1,1}  // F
};

void setup() {
  for(int i = 0; i < 8; i++) {
    pinMode(segmentPins[i], OUTPUT);
  }

  pinMode(buttonPin, INPUT_PULLUP);

  displayHex(counter);
}

void loop() {
  bool currentButtonState = digitalRead(buttonPin);

  if (lastButtonState == HIGH && currentButtonState == LOW) {
    counter++;
    if (counter > 15) counter = 0;

    displayHex(counter);
    delay(200);
  }

  lastButtonState = currentButtonState;
}

void displayHex(int num) {
  for(int i = 0; i < 7; i++) {
    digitalWrite(segmentPins[i], hexPatterns[num][i] ? LOW : HIGH);
  }

  // DP mati
  digitalWrite(segmentPins[7], HIGH);
}

##Penjelasan Kode
segmentPins[8] menyimpan pin seven segment yang digunakan pada percobaan 2B.
buttonPin menyatakan pin push button, yaitu pin 2.
counter digunakan untuk menyimpan nilai tampilan saat ini.
lastButtonState digunakan untuk membandingkan kondisi tombol sebelumnya.
hexPatterns[16][7] berisi pola karakter 0 sampai F.
Pada setup(), semua pin segment diatur sebagai output dan tombol diatur sebagai INPUT_PULLUP.
Pada loop(), program membaca kondisi tombol dan mendeteksi perubahan dari HIGH ke LOW.
Jika tombol ditekan, nilai counter bertambah satu. Jika melebihi 15, maka kembali ke 0.
Fungsi displayHex(int num) digunakan untuk memperbarui tampilan seven segment sesuai nilai counter.

#Hasil Percobaan
Pada percobaan ini, seven segment berhasil menampilkan nilai counter yang bertambah setiap kali push button ditekan. Setelah mencapai nilai F, counter kembali ke 0. Tampilan berubah sesuai input dari tombol.

Jawaban Pertanyaan Praktikum 2B

1. Gambarkan rangkaian schematic yang digunakan pada percobaan

![Skema Percobaan 2B](dokumentasi/skema2B.jpg)

2. Mengapa pada push button digunakan mode INPUT_PULLUP
Mode INPUT_PULLUP digunakan agar pin input memiliki resistor pull-up internal, sehingga pembacaan tombol lebih stabil dan tidak mudah mengalami kondisi floating.
3. Jika salah satu LED segmen tidak menyala, apa kemungkinan penyebabnya
Kemungkinan penyebabnya antara lain kabel jumper longgar, kaki seven segment tidak terhubung dengan baik, resistor bermasalah, pin salah, atau pola program tidak sesuai dengan wiring.
4. Modifikasi rangkaian dan program dengan dua push button
Rangkaian dapat dimodifikasi dengan menambahkan satu push button lagi, misalnya pada pin 3. Tombol pertama digunakan untuk increment dan tombol kedua untuk decrement, sehingga counter dapat bertambah maupun berkurang.

##Kesimpulan
1. GPIO pada Arduino Uno dapat digunakan sebagai input maupun output digital untuk mengendalikan komponen elektronika sederhana.
2. Pada Percobaan 2A, seven segment berhasil menampilkan karakter heksadesimal 0 sampai F secara berurutan dengan jeda 1 detik sesuai pola data yang disimpan dalam array digitPattern.
3. Pada Percobaan 2B, push button berhasil digunakan sebagai input digital untuk menambah nilai counter pada seven segment setiap kali tombol ditekan.
4. Penggunaan mode INPUT_PULLUP membantu menjaga kestabilan pembacaan tombol, sedangkan pembandingan kondisi tombol saat ini dan sebelumnya membuat perubahan nilai counter berlangsung lebih terkontrol.
5. Hasil praktikum menunjukkan bahwa kesesuaian antara rangkaian, konfigurasi pin, dan logika program sangat penting agar tampilan seven segment dapat bekerja dengan benar sesuai yang diharapkan.

