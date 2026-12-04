<p align="center">
  <img src="assets/kopon-logo.png" alt="KOPON" width="150">
</p>

<h1 align="center">KOPON</h1>

<p align="center">
  <b>Sarsıntı başladığı an evinizdekileri uyaran IoT sistemi</b><br>
  Dinler · Haber verir · Uyarır
</p>

<p align="center">
  <a href="https://www.koponline.com"><b>koponline.com</b></a>
</p>

---

## KOPON nedir?

KOPON, evinizdeki sarsıntıyı kendi sensörüyle algılayan ve aynı evdeki ünite ile televizyona saniyeler içinde sesli ve görsel uyarı gönderen bir sistemdir.

Telefondan bağımsız çalışır: Telefon sessizdeyken, başka bir odadayken ya da gece uykudayken de evdeki ünite yüksek sesle uyarır.

Kayseri'de geliştirildi. Kayseri ve Çanakkale'deki evlerde kurulu ve çalışıyor; hizmet alanı Türkiye geneli.

## Sistemin parçaları

<p align="center">
  <img src="assets/kopon-cihazlar.jpg" alt="KOPON sensör, ünite ve KOPON TV" width="900">
</p>

| Parça | Görevi |
|---|---|
| **KOPON-S · Sensör** | Evdeki sarsıntıyı algılar, kapı çarpması gibi kısa darbeleri ayırt eder ve merkeze bildirir. |
| **Merkez** | Bildirimi alır, aynı evdeki KOPON cihazlarına iletir ve cihazların çalışıp çalışmadığını sürekli izler. |
| **KOPON-U · Ünite** | Yüksek sesli siren ve ışıkla uyarır. |
| **KOPON TV** | Televizyona HDMI ile bağlanır ve kendi sarsıntı sensörü vardır. Uyarıyı izlenen yayının üstüne getirir. |

## Nasıl çalışır?

```mermaid
flowchart LR
    S["KOPON-S<br/>Sensör"] -->|sarsıntı| M["Merkez"]
    M --> U["KOPON-U<br/>Ünite"]
    M --> T["KOPON TV"]
    TS["KOPON TV'nin<br/>kendi sensörü"] -.->|yerel uyarı| T
```

1. Sensör sarsıntıyı algılar.
2. Merkez, evinizdeki KOPON cihazlarına iletir.
3. Ünite ve televizyon sesli ve görsel olarak uyarır.

**Her set kendi evini korur:** Bir evdeki sensör yalnızca o evdeki cihazları uyarır.

## KOPON TV

<p align="center">
  <img src="assets/kopon-tv-alarm.jpg" alt="KOPON TV alarm ekranı (canlandırma)" width="520">
</p>

Televizyonun HDMI girişine bağlanan küçük bir kutu. Sarsıntıyı kendi sensörüyle algılar ve uyarıyı, izlediğiniz yayının üstüne ekranda ve sesle getirir.

<sub>Görsel canlandırmadır. Televizyon kapalıyken kendiliğinden açılması, televizyonunuzun modeline bağlıdır.</sub>

## Canlı KOPON ağı

<p align="center">
  <img src="assets/kopon-canli-ag.jpg" alt="koponline.com canlı KOPON ağı" width="900">
</p>

[koponline.com](https://www.koponline.com) üzerindeki canlı harita, KOPON ile korunan konutları ve cihazların anlık durumunu gösterir. Konumlar ilçe düzeyinde ve yaklaşık olarak gösterilir; kişisel bilgi yer almaz.

## Gizlilik

<p align="center">
  <img src="assets/kopon-sizi-degil-yeri-dinler.jpg" alt="KOPON sizi değil, yeri dinler" width="420">
</p>

**KOPON sizi değil, yeri dinler.** Cihazlarda mikrofon, kamera ya da konum takibi yoktur. Merkeze yalnızca cihazların çalışma durumu ve sarsıntı ölçümleri gider.

## Teknoloji

ESP8266 · ESP32 · MPU6050 / MPU6500 hareket sensörü · Raspberry Pi 4 (merkez) · Raspberry Pi Zero 2 W (KOPON TV) · Python · FastAPI · PostgreSQL

## Önemli not

KOPON resmi bir deprem erken uyarı sistemi değildir; depremi önceden tahmin etmez ve büyüklüğünü ölçmez. Resmi uyarı sistemlerinin yerini almaz, onlara ek bir katmandır. Uyarı için cihazların elektriğe ve internete bağlı olması gerekir. Acil durumda **112**.

## İletişim

- 🌐 [koponline.com](https://www.koponline.com)
- ✉️ koponlinetr@gmail.com
- 📷 Instagram: [@koponlinetr](https://www.instagram.com/koponlinetr/)

---

## English

**KOPON** is an IoT system that detects shaking in your home with its own sensor and, within seconds, alerts the unit and the TV in the same home with sound and light. It works independently of your phone, so it still alerts you when your phone is on silent or while you are asleep.

The system has a sensor (KOPON-S), a central server, an alarm unit (KOPON-U) and KOPON TV, a small HDMI box with its own shake sensor that brings the alert on top of whatever is playing. Each set protects only its own home. Developed in Kayseri, Türkiye.

KOPON is not an official earthquake early warning system. It does not predict earthquakes or measure their magnitude, and it does not replace official warning systems.

---

<sub>© 2026 Kaan Oral Polat. Tüm hakları saklıdır. KOPON® tescilli bir markadır. Bu depoda kaynak kod yer almaz.</sub>
