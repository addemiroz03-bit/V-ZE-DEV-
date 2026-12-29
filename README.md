
# Dijital Masal Sandığım
### Anadolu'nun Anlatı Dünyası

**Hazırlayan:** Ayşe Nur Demiröz  
**Ders:** Programlamaya Giriş-1  
**Proje Türü:** Final Projesi

## Proje Hakkında

Dijital Masal Sandığım, Türk halk masallarını dijital ortamda bir araya getirmek, kullanıcıların masalları okuyup keşfetmesini sağlamak ve masal metinlerini Python kullanarak analiz etmek amacıyla geliştirilmiş bir web projesidir.

Proje, Anadolu'nun kültürel anlatı geleneğinden ilham alan görsel tasarımı; metin analizi ve API entegrasyonu özellikleriyle bir araya getirir.

## Projenin Özellikleri

- Sekiz farklı Türk masalını görüntüleme ve okuma.
- Masallar arasında arama yapabilme.
- Okuma alanında yazı boyutunu değiştirebilme.
- Open Library API ile kitap arama ve keşfetme.
- Python ile masal metinlerini analiz etme.
- Kelime sıklığı ve farklı kelime sayısı hesaplama.
- TF-IDF yöntemiyle ayırt edici anahtar kelimeleri belirleme.
- Kelime bulutu ve grafiklerle analiz sonuçlarını görselleştirme.
- Web sitesinde masal analiz sonuçlarını görüntüleme.

## Kullanılan Teknolojiler

**Web geliştirme**
- HTML5
- CSS3
- JavaScript

**Veri analizi**
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- WordCloud
- TF-IDF

**API**
- Open Library API

## Masal İçerikleri

Projede yer alan sekiz masal:

1. Gül Güzeli
2. Yarım Akıllı Mehmet
3. Altın Saçlı Kardeşler
4. At-Cin ile Cadı
5. Kül Oğlan
6. Bir Parça Ciğer İçin
7. Rüzgâr İblisi
8. Karga Peri

## Metin Analizi

Masal metinleri Python kullanılarak analiz edilmiştir.

Analiz sürecinde HTML dosyasından masal metinleri çıkarılmış, metin temizleme ve stop words işlemleri uygulanmıştır. Ardından kelime sıklıkları hesaplanmış, TF-IDF yöntemiyle masallara özgü anahtar kelimeler belirlenmiş ve sonuçlar grafiklerle görselleştirilmiştir.

**Analiz sonuçları:**
- Toplam masal: 8
- Toplam temizlenmiş kelime: 1353
- Farklı kelime sayısı: 831
- En sık kullanılan kelime: genç (28 kez)

## API Entegrasyonu

Web sitesinde Open Library API kullanılarak kitap keşif alanı oluşturulmuştur.

Kullanıcı arama yaptığında API üzerinden kitap verileri alınır ve JavaScript aracılığıyla sayfada görüntülenir. Kitap adı, yazar, yayın yılı ve mevcutsa kapak görseli kullanıcıya sunulur.

## Proje Dosya Yapısı

```text
DIJITAL-MASAL-SANDIGIM-FINAL/
│
├── index.html
├── README.md
│
├── data/
│   └── masal_analizleri.json
│
└── colab/
    └── Dijital_Masal_Sandigim_Metin_Analizi.ipynb
```

## Projeye Erişim

**Canlı Web Sitesi:**  
https://addemiroz03-bit.github.io/V-ZE-DEV-/

**GitHub Deposu:**  
https://github.com/addemiroz03-bit/V-ZE-DEV-

## Sonuç

Dijital Masal Sandığım projesiyle geleneksel Türk masallarını dijital bir okuma ortamına taşımanın yanı sıra web geliştirme, Python ile metin analizi ve API entegrasyonu konularında uygulamalı bir çalışma gerçekleştirilmiştir.
