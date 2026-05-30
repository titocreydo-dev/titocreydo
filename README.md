# IoT Multi-Broker Dashboard

## Deskripsi
Website dashboard untuk mengontrol dan memonitor sistem IoT berbasis ESP32 menggunakan 3 MQTT broker serta fitur voice command.

## Fitur
- Multi MQTT Broker (3 broker)
- Monitoring suhu & kelembapan
- Kontrol 4 relay
- Mode strobo & kiri-kanan
- Voice command bahasa Indonesia
- Visualisasi 3D (Three.js)

## Teknologi
- HTML, CSS, JavaScript
- MQTT.js
- Three.js
- Web Speech API

## Cara Menjalankan
1. Buka file `index.html`
2. Pastikan koneksi internet aktif
3. Pastikan ESP32 sudah publish ke topic MQTT

## MQTT Topic
- Sensor: `gusli/iot-multibroker/sensor`
- Relay: `gusli/iot-multibroker/relay/#`

## Author
Nama: Tito Creydo Silitonga

