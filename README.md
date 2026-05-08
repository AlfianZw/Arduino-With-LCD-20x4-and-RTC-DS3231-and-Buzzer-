# Arduino Digital Clock with LCD 20x4, RTC DS3231, and Buzzer

Proyek ini adalah jam digital berbasis Arduino UNO yang menampilkan tanggal dan waktu pada modul LCD 20x4, menggunakan modul RTC DS3231 sebagai sumber waktu, dan dilengkapi bunyi buzzer setiap detik.

## Fitur

- Tampilan waktu real-time (jam:menit:detik)
- Tampilan tanggal lengkap: hari, tanggal, bulan, tahun
- Dukungan nama hari dalam bahasa Indonesia
- Output bunyi dengan buzzer setiap 250 ms
- Ditujukan untuk penggunaan dengan Arduino UNO

## Hardware

Komponen utama:

- Arduino UNO
- LCD 20x4 dengan interface paralel (Heat LiquidCrystal)
- Modul RTC DS3231
- Buzzer aktif atau pasif

## Koneksi Pin

### LCD 20x4

- RS  -> D7
- EN  -> D6
- D4  -> D5
- D5  -> D4
- D6  -> D3
- D7  -> D2

### RTC DS3231

- SDA -> A4
- SCL -> A5
- VCC -> 5V
- GND -> GND

### Buzzer

- Buzzer -> D8
- GND -> GND

> Catatan: Kode juga mengatur `pinMode(10, OUTPUT)` meskipun pin D10 tidak digunakan dalam loop. Buzzer sebenarnya dipicu menggunakan `tone(8, 1000, 50)`.

## Perpustakaan yang digunakan

- `RTClib` oleh Adafruit
- `LiquidCrystal` oleh F. Malpartida

## PlatformIO

Konfigurasi PlatformIO terdapat di `platformio.ini`:

```ini
[env:uno]
platform = atmelavr
board = uno
framework = arduino
lib_deps =
	adafruit/RTClib@^2.1.4
	fmalpartida/LiquidCrystal@^1.5.0
```

## Cara Build dan Upload

1. Buka proyek di PlatformIO.
2. Sambungkan Arduino UNO ke komputer.
3. Jalankan `Build` untuk kompilasi.
4. Jalankan `Upload` untuk mengunggah sketch ke papan.

## File Utama

- `src/main.cpp` : Program utama jam digital dengan tampilan LCD dan RTC.

## Lisensi

Gunakan dan modifikasi sesuai kebutuhan. Tidak ada lisensi khusus yang disertakan.
