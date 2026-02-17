# 💡 Based Symmetric Lamp Controller

Based Symmetric Lamp Controller adalah proyek sistem kontrol lampu simetris yang dirancang untuk mengontrol dua atau lebih lampu agar menyala secara seimbang (mirror/symmetric). Sistem ini cocok digunakan untuk dekorasi ruangan, setup gaming, pencahayaan studio, maupun instalasi smart home sederhana.

---

## 🚀 Fitur Utama

- 🔄 Sinkronisasi lampu kanan dan kiri secara simetris
- 💡 Mode ON/OFF otomatis
- 🎚️ Kontrol kecerahan (opsional jika menggunakan PWM)
- 📡 Dapat dikembangkan dengan IoT (ESP8266 / ESP32)
- 🎵 Bisa dikembangkan dengan mode responsif musik
- 🌙 Mode sensor cahaya otomatis (LDR)

---

## 🛠️ Teknologi yang Digunakan

- Arduino / ESP32 / ESP8266
- LED Strip / LED Module
- Transistor / MOSFET (untuk kontrol arus lebih besar)
- Sensor LDR (opsional)
- Modul Bluetooth / WiFi (opsional)

---

## 📦 Cara Kerja Sistem

1. Sistem membaca input (saklar / sensor / sinyal).
2. Microcontroller memproses data.
3. Output dikirim secara bersamaan ke kedua sisi lampu.
4. Lampu menyala dengan pola simetris.

---

## 🔌 Skema Dasar

- Pin Output A → Lampu Kiri
- Pin Output B → Lampu Kanan
- Ground disatukan
- Power supply sesuai kebutuhan LED

---

## ▶️ Cara Menjalankan

1. Upload kode ke Arduino / ESP32 menggunakan Arduino IDE.
2. Sambungkan rangkaian sesuai skema.
3. Nyalakan power supply.
4. Lampu akan menyala secara simetris.

---

## 📈 Pengembangan Selanjutnya

- Integrasi dengan aplikasi Android
- Web dashboard untuk kontrol jarak jauh
- Mode efek animasi (fade in/out)
- Integrasi dengan sistem smart home

---

## 📄 Lisensi

Proyek ini bersifat open-source dan dapat dikembangkan sesuai kebutuhan.

---

## 👤 Author

Dikembangkan oleh [aryandinoer]

Jika proyek ini membantu, jangan lupa ⭐ repository ini!ì
const int lampLeft = 9;
const int lampRight = 10;

void setup() {
  pinMode(lampLeft, OUTPUT);
  pinMode(lampRight, OUTPUT);
}

void loop() {
  // Fade In
  for (int brightness = 0; brightness <= 255; brightness++) {
    analogWrite(lampLeft, brightness);
    analogWrite(lampRight, brightness);
    delay(10);
  }

  // Fade Out
  for (int brightness = 255; brightness >= 0; brightness--) {
    analogWrite(lampLeft, brightness);
    analogWrite(lampRight, brightness);
    delay(10);
  }
}
