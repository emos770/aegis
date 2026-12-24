# AEGIS: Yangında Güvenli Tahliye Sistemi

Krokisi karışık büyük yapılarda yangını erken algılayıp insanlara hangi odanın güvenli, hangisinin tehlikeli olduğunu gösteren prototip.

**TEKNOFEST Güneydoğu 2026 (Şanlıurfa)** · Kategori: İnsanlık Yararına Teknolojiler / Afet Yönetimi · 7 kişilik ekip

## Problem
Büyük ve karmaşık binalarda yangın çıktığında insanlar hangi yöne gideceğini bilemeyebilir ve farkında olmadan tehlikeye doğru ilerleyebilir.

## Çözüm
Odalardaki sensörler ve bahçedeki kamera yangını algılar, durum BLE ile mobil uygulamaya aktarılır.

## Prototip
- 5 oda ve 1 bahçe
- Her odada yangın takibi için 3 farklı sensör: IR Alev Sensörü, SHT31, MQ-2
- Bahçede OpenCV ile alev algılayan kamera

## Mobil uygulama
Flutter ile geliştirildi. BLE üzerinden aldığı bilgiyle güvenli ve tehlikeli odaları gösterir.

## Sistem akışı
1. Sensörler ve kamera ortamı izler.
2. Yangın belirtisi algılanır.
3. Bilgi BLE ile telefona gönderilir.
4. Uygulama tehlikeli ve güvenli alanları gösterir.

## Benim rolüm
Takım kaptanlığı yaptım ve mobil uygulamayı geliştirdim.

## Fotoğraflar
<img width="640" height="1400" alt="WhatsApp Image 2026-12-24 at 21 37 27" src="https://github.com/user-attachments/assets/5b4f445a-e1dd-44e1-b26c-1b808626a0f0" />

## Not
Bu bir prototiptir; gerçek bir yangın güvenlik sisteminin yerini tutmaz.

## Geliştirici
Emirhan Yeğenoğlu · [Web sitem](https://emirhanye.netlify.app/) · [GitHub](https://github.com/emos770)
