# 📊 Öğrenci Not Simülasyonu ve Analiz Sistemi

![C++](https://img.shields.io/badge/Dil-C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Konsol Uygulaması](https://img.shields.io/badge/Tür-Konsol%20Simülasyonu-0F766E?style=flat-square)
![Lisans](https://img.shields.io/badge/Lisans-MIT-17365D?style=flat-square)

## 📝 Proje Hakkında

Bu proje, C++ programlama dili kullanılarak geliştirilmiş bir **Öğrenci Notlandırma ve İstatistiksel Analiz Sistemidir**.

Uygulama, kullanıcı tarafından belirlenen değerlendirme ağırlıklarına (vize, kısa sınavlar, ödevler, final vb.) göre bir sınıf ortamı simüle eder. Öğrenci isimleri ve sınav notları belirli aralıklarla rastgele üretilir; ardından sınıf ortalaması, standart sapma ve harf notu dağılımı hesaplanarak konsol ekranında raporlanır.

## ✨ Özellikler

- **Dinamik Ağırlıklandırma:** Vize, kısa sınav, ödev ve yıl içi/final değerlendirme oranları kullanıcı tarafından belirlenir.
- **Rastgele Sınıf Simülasyonu:** Öğrenci ad-soyadları ve notları her çalıştırmada farklı senaryolarla üretilir.
- **İstatistiksel Analiz:**
  - Sınıf ortalaması hesaplama
  - Standart sapma (Standard Deviation) analizi
  - En yüksek ve en düşük not takibi
- **Harf Notu Dağılımı:** Öğrencilerin başarı puanlarına göre harf notları atanır ve dağılım raporlanır.

## 🛠️ Teknolojiler

- **Dil:** C++
- **Standart Kütüphaneler:** `<iostream>`, `<iomanip>`, `<limits>`, `<cstdlib>`, `<ctime>`, `<string>`, `<cmath>`
- **Veri Yapıları:** `struct` (`Ogrenci`) ve dinamik diziler

## 📁 Proje Yapısı

```text
student-grading-system/
├── .gitignore
├── LICENSE
├── main.cpp
└── README.md
```

## 🚀 Kurulum ve Çalıştırma

### 1. Depoyu Klonlayın

```bash
git clone https://github.com/aliselman24/student-grading-system.git
cd student-grading-system
```

### 2. Derleyin ve Çalıştırın

**Linux / macOS:**

```bash
g++ main.cpp -o grading-system
./grading-system
```

**Windows (MinGW / PowerShell):**

```powershell
g++ main.cpp -o grading-system.exe
.\grading-system.exe
```

## 📄 Lisans

Bu proje [MIT Lisansı](LICENSE) ile lisanslanmıştır.
