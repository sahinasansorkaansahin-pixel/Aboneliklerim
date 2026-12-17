# 📱 Aboneliklerim (Subscription Manager)

Aboneliklerim, kullanıcıların dijital ve fiziksel aboneliklerini tek bir merkezden, modern bir arayüzle takip etmelerini sağlayan Android uygulamasıdır.

Uygulama Kotlin ve modern Android geliştirme standartları gözetilerek geliştirilmiştir. Bu depo, uygulamanın kaynak kodlarını içerir ve geliştirici topluluğunun projeye katkıda bulunmasını kolaylaştırmak amacıyla belgelendirilmiştir.

## ✨ Temel Özellikler

- **20 Dil Desteği:** Uygulama içi dil seçici ile Türkçe, İngilizce, Almanca, Fransızca, İtalyanca, İspanyolca, Portekizce, Hollandaca, İsveççe, Norveççe, Danca, Fince, Lehçe, Çekçe, Azerice, Japonca, Korece, Tayca, Arapça ve Ukraynaca dahil 20 dilde tam yerelleştirme (RTL desteği dahil).
- **Canlı Döviz Kurları:** Abonelik fiyatları anlık kur bilgisiyle tek para biriminde toplanır. Kurlar önce Firestore `global/currency_rates` dokümanından, ardından `open.er-api.com` API'sinden alınır; 4 saatlik önbellek ile çevrimdışı kullanım desteklenir.
- **Akıllı Streaming Fiyat Veritabanı:** Netflix, Spotify, Apple Music ve Amazon Prime Video için 20 ülkede resmi güncel fiyatlar `streaming_prices.json` içinde tutulur. Fiyatlar `update_streaming_prices.py` betiğiyle otomatik güncellenir (GitHub Actions ile haftalık).
- **Harcama Raporları:** Düzenli (REGULAR) ve tek seferlik (ONE-TIME) abonelikler için ayrı rapor ekranı; günlük/haftalık/aylık/yıllık periyot seçimi, aylık harcama trendi grafiği ve kategori bazlı kırılım içerir.
- **Abonelik Yönetimi:** Tek seferlik ödemeler, periyot bazlı tekrarlayan abonelikler (günlük/haftalık/aylık/yıllık, özel periyot değeri), arşivleme, kategori/etiket ve HEX renk kişiselleştirmesi.
- **Ana Ekran Widget'ları:** Tüm aboneliklerin özeti ve tek seferlik ödemelerin listesi için iki ayrı ana ekran widget'ı.
- **Yerel Bildirim Sistemi:** `AlarmManager` + `BroadcastReceiver` ile ödeme gününden önce (1, 3, 7 gün vb.) yerel bildirimler.
- **Akıllı Karanlık Mod:** Cihaz saatine göre (19:00 - 07:00) otomatik devreye giren dinamik tema.
- **Premium & Güvenlik:** Google Play Billing entegrasyonu, Play Integrity API doğrulaması ve Firebase tabanlı bulut yedekleme/geri yükleme.
- **Modern UI:** `ViewPager2` tanıtım ekranı, `BottomSheetDialog` filtre/sıralama menüleri, Material Design bileşenleri.

## 🛠️ Teknik Altyapı ve Stack

- **Dil:** Kotlin
- **Arayüz:** Vanilla XML (Material Design, CardView, ViewPager2, Glide)
- **Veri Saklama:** `SharedPreferences` + `Gson` (yerel JSON); bulut senkronizasyon için Firebase Firestore
- **Backend:** Firebase Auth + Firestore (yedekleme, kur verileri, premium durum doğrulama)
- **Arka Plan:** `AlarmManager`, `NotificationManager`, `WorkManager`
- **Fiyat Verisi:** `assets/streaming_prices.json` + otomatik güncelleme pipeline'ı (`.github/workflows`)

## 🚀 Kurulum ve Çalıştırma

1. Projeyi Android Studio'ya aktarın (File -> Open -> `Aboneliklerim` klasörünü seçin).
2. Gradle senkronizasyonunun bitmesini bekleyin.
3. Minimum SDK: API 24 (Android 7.0). Hedef/Compile SDK: API 36.
4. Firebase özellikleri (bulut yedekleme, kur verileri, premium doğrulama) için `app/google-services.json` dosyasını Firebase konsolundan ekleyin; dosya yoksa uygulama yerel modda çalışmaya devam eder.
5. Cihazınızı bağlayın veya emülatörü başlatıp **Run** butonuna tıklayın.

## 🤝 Geliştiriciler İçin Notlar (Nasıl Yardımcı Olabilirsiniz?)

Proje kararlı çalışıyor ancak mimari olarak büyümeye ve refactor edilmeye ihtiyacı var. Aşağıdaki konularda katkı (PR) beklenmektedir:

1. **Room Database Göçü:** Veriler `Gson` ile `SharedPreferences`'ta tutuluyor. Veri büyüdükçe performans kaybı yaratabilir; `Room` veya `SQLite` geçişi iyi olur.
2. **MVVM ve State Management:** UI mantığı ve iş mantığı `Activity`/`Fragment` sınıfları içinde iç içe. MVVM mimarisine taşınması faydalı olur.
3. **Deprecated API'lerin Güncellenmesi:** `startActivityForResult` gibi eski yapılandırmalar `ActivityResultLauncher` ile modernize edilebilir.
4. **Test Coverage:** Birim ve UI testleri eklenebilir.

Daha detaylı teknik bilgi için **[ARCHITECTURE.md](ARCHITECTURE.md)** dosyasını, streaming fiyat sisteminin detayları için **[STREAMING_SYSTEM_README.md](STREAMING_SYSTEM_README.md)** dosyasını okuyun. Katkı sağlamak için **[CONTRIBUTING.md](CONTRIBUTING.md)** kılavuzuna bakın.

---
**Geliştiren:** Falcon APP Studios & Topluluk
