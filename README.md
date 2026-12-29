# Akıllı Hava Durumu ve Afet Analiz Botu

## Proje Hakkında
Bu proje, İstanbul'un güncel hava durumu verilerini gerçek zamanlı olarak Open-Meteo API üzerinden alır. Python ve Pandas kullanarak verileri analiz eder, Gemini yapay zeka modeli ile hava durumu raporu oluşturur ve sonuçları Telegram botu aracılığıyla kullanıcıya gönderir.

## Projenin Amacı
Gerçek hava durumu verilerini otomatik olarak analiz ederek kullanıcıya anlaşılır bir rapor sunmak ve olası riskli hava koşulları hakkında bilgilendirme yapmaktır.

## Kullanılan Teknolojiler
- Python
- Google Colab
- Open-Meteo API
- Pandas
- Matplotlib
- Google Gemini API
- Telegram Bot API

## Veri İşleme Süreci
1. Open-Meteo API üzerinden İstanbul'un hava durumu verileri alınır.
2. Pandas ile veriler düzenlenir, gruplandırılır ve analiz edilir.
3. Matplotlib ile hava durumu grafikleri oluşturulur.
4. Gemini modeli ile analiz raporu hazırlanır.
5. Telegram botu aracılığıyla rapor ve grafik gönderilir.

## Kurulum
Gerekli Python kütüphaneleri:

```bash
pip install -r requirements.txt
```

Proje Google Colab üzerinde çalıştırılabilir. API anahtarları ve Telegram bot bilgileri Colab Secrets üzerinden güvenli şekilde tanımlanmalıdır.

## Önemli Not
Projede kullanılan risk eşikleri örnek analiz kriterleridir. Bu sistem resmi meteorolojik uyarı veya doğal afet tahmin sistemi değildir.
