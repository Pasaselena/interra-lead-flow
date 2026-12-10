# Interra LeadFlow

Satış ekiplerinin potansiyel müşterilerini (lead), kampanyalarını ve görevlerini tek yerden takip etmesi için geliştirilen bir CRM arayüzü. Interra Technology'deki stajım sırasında geliştirdim.

> **Durum:** Geliştirme aşamasında. Bu depoda arayüz (frontend) bulunuyor. Java ve Spring Boot ile yazılan backend başlangıç aşamasında ve henüz eklenmedi; uygulama şimdilik örnek verilerle çalışıyor ve girilen kayıtlar sayfa yenilenince sıfırlanıyor.

## Özellikler

- **Genel bakış:** Adayların, satışların ve görevlerin özetini ve grafiklerini gösteren panel
- **Müşteri adayları:** Arama, durum ve sorumlu filtresi, kayıt ekleme ve düzenleme
- **Harita:** Adayların İstanbul haritasında ilçelere göre gösterimi ve filtrelenmesi
- **Satış fırsatları:** Görüşmeden kazanıldı/kaybedildi aşamasına kadar satış takibi
- **Görevler ve takvim:** Aylık takvim, görev ekleme, düzenleme ve tamamlama
- **Kampanyalar:** Kampanya listesi ve detayı, müşterilere e-posta hazırlama ve önizleme (demo, gerçek e-posta gönderilmez)
- **Raporlar:** Aday kaynakları, satış aşamaları ve satış kazanma oranı

Türkçe ve İngilizce dil desteğinin çeviri altyapısı hazır; ekranlara bağlanması sürüyor.

## Kullanılan teknolojiler

| Alan | Teknoloji |
| --- | --- |
| Arayüz | React 18, TypeScript |
| Harita | Leaflet, OpenStreetMap |
| Derleme | Vite |
| Kod kontrolü | Oxlint |

## Kurulum

Node.js 20.19+ ya da 22.12+ gerekir.

```bash
git clone https://github.com/Pasaselena/interra-lead-flow.git
cd interra-lead-flow/FrontEnd
npm ci
npm run dev
```

Terminalde görünen adresi (genellikle `http://localhost:5173`) tarayıcıda açın.

| Komut | Görevi |
| --- | --- |
| `npm run dev` | Geliştirme sunucusunu başlatır |
| `npm run build` | Tipleri kontrol eder ve yayın sürümünü oluşturur |
| `npm run lint` | Kodu Oxlint ile denetler |
| `npm run test:charts` | Grafik hesaplamalarını test eder |

## Proje yapısı

```text
FrontEnd/
├── public/            Uygulama simgesi
├── scripts/           Grafik hesaplama testi
└── src/
    ├── components/    Ekranlar ve arayüz bileşenleri
    ├── data/          Veri tipleri ve örnek veriler
    ├── locales/       Türkçe ve İngilizce çeviriler
    ├── utils/         Grafik ve rapor hesaplamaları
    └── App.tsx        Ortak veriler ve sayfa geçişleri
```

## Sıradaki adımlar

- Spring Boot backend'inin eklenmesi ve arayüze bağlanması
- Kayıtların veritabanında saklanması
- Dil desteğinin bütün ekranlara yayılması
