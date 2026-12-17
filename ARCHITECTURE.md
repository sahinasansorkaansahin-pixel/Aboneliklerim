# 🏗️ Aboneliklerim — Mimari Dokümantasyon

Bu doküman, Aboneliklerim Android uygulamasının teknik mimarisini açıklar.

> **Not:** Proje şu an klasik Android mimarisi kullanır: `Activity`/`Fragment` + `View` tabanlı UI, iş mantığı sınıflar içinde. MVVM'e geçiş planlanmaktadır (bkz. CONTRIBUTING.md).

---

## 1. Genel Bakış

```
┌─────────────────────────────────────────────────────────┐
│                     UI Katmanı                          │
│  SplashActivity → OnboardingActivity → MainActivity     │
│  (ViewPager2: Home / Upcoming / Reports / More)         │
│  + AddEditActivity, DetailActivity, PremiumActivity     │
└──────────────┬──────────────────────────────────────────┘
               │
┌──────────────▼──────────────────────────────────────────┐
│                  Servis & Yardımcı Katmanı              │
│  CurrencyService   FirebaseManager   BillingManager     │
│  IntegrityHelper   LocaleHelper      ThemeHelper        │
│  DateFormatHelper  DisplayHelper     Notification*      │
└──────────────┬──────────────────────────────────────────┘
               │
┌──────────────▼──────────────────────────────────────────┐
│                    Veri Katmanı                         │
│  SharedPreferences (subs_list JSON) + Gson              │
│  SharedPreferences (currency_prefs: rates + timestamp)  │
│  Firebase Auth + Firestore (yedekleme, global kurlar)   │
│  assets/streaming_prices.json (platform fiyatları)      │
└─────────────────────────────────────────────────────────┘
```

---

## 2. Paket Yapısı

Tüm kaynak kod `app/src/main/java/com/aboneliklerim/app/` altındadır (~7.200 satır Kotlin, 34 dosya).

| Dosya | Sorumluluk |
|---|---|
| `AbonelikApp.kt` | `Application` sınıfı; tema/lokalizasyon başlangıcı |
| `MainActivity.kt` | Alt navigasyonlu ana kapsayıcı; dil seçimi, tema |
| `SplashActivity.kt` | Açılış ekranı, onboarding kontrolü |
| `OnboardingActivity.kt` | ViewPager2 tanıtım akışı |
| `HomeFragment.kt` | Abonelik listesi, arama/filtre/sıralama |
| `UpcomingFragment.kt` | Yaklaşan ödemeler |
| `ReportsFragment.kt` | REGULAR/ONETIME harcama raporları |
| `MoreFragment.kt` | Ayarlar, yedekleme, premium, dil/tema |
| `AddEditActivity.kt` | Abonelik oluşturma/düzenleme (en büyük ekran, ~920 satır) |
| `DetailActivity.kt` | Abonelik detay görünümü |
| `ReportsActivity.kt` | Rapor ekranı sarmalayıcı |
| `SubscriptionModels.kt` | `Subscription` data class + `SubAdapter` (RecyclerView) |
| `SpendingTrendChartView.kt` | Özel `View` ile çizilen harcama trendi grafiği |
| `CurrencyService.kt` | Kur çekme, önbellek, TRY üzerinden çapraz çeviri |
| `CurrencyHelper.kt` | Para birimi sembolleri/sembol formatları |
| `FirebaseManager.kt` | Auth + Firestore senkronizasyonu |
| `BillingManager.kt` | Google Play Billing (premium) |
| `IntegrityHelper.kt` | Play Integrity API doğrulaması |
| `PresenceManager.kt` | Çevrimiçi varlık/presence takibi |
| `NotificationScheduler.kt` / `NotificationReceiver.kt` | Hatırlatma bildirimleri |
| `BootReceiver.kt` | Cihaz açılışında alarm yeniden kurulumu |
| `SubscriptionWidget.kt` / `SubscriptionOneTimeWidget.kt` | Ana ekran widget'ları |
| `LocaleHelper.kt` / `ThemeHelper.kt` / `DateFormatHelper.kt` / `DisplayHelper.kt` | Yardımcılar |
| `ColorPickerView.kt` / `TagsActivity.kt` / `MoreActivity.kt` / `PremiumActivity.kt` / `BaseActivity.kt` | UI bileşenleri ve ekranlar |

---

## 3. Veri Modeli

```kotlin
data class Subscription(
    val id: String,
    val name: String,
    val price: Double,
    val period: String,            // "daily" | "weekly" | "monthly" | "yearly" | "one-time"
    val periodValue: Int = 1,      // "her 3 ay" gibi özel periyotlar
    val category: String,
    val startDate: String,         // "yyyy-MM-dd"
    val currency: String = "TRY",
    val color: String = "#6366f1",
    val notifyDaysBefore: Int = 3,
    val notifyTime: String = "09:00",
    val note: String = "",
    val paymentMethod: String = "",
    var isArchived: Boolean = false,
    var sharedWith: Int = 1,
    var sharedContacts: List<SharedContact>? = emptyList(),
    var imagePath: String? = null
)
```

- **Depolama:** Tüm abonelikler `SharedPreferences` içinde `subs_list` anahtarında Gson ile serileştirilmiş JSON olarak tutulur. Veritabanı kullanılmamaktadır.
- **Kişisel veri:** Profil ve abonelikler Firebase Auth + Firestore üzerinden yedeklenir/geri yüklenir (`FirebaseManager.syncDataToCloud` / `fetchDataFromCloud`).

---

## 4. Döviz Kuru Pipeline'ı

`CurrencyService` (object) merkezi kur yönetimidir:

1. **Kaynak 1 — Firestore:** `global/currency_rates` dokümanı (tüm kullanıcılar tarafından paylaşılan güncel kurlar).
2. **Kaynak 2 — REST fallback:** `https://open.er-api.com/v6/latest/TRY` (10 sn timeout).
3. **Önbellek:** `currency_prefs` SharedPreferences → `exchange_rates` (JSON map) + `last_update_time`. Tazelik eşiği: **4 saat** (`0xdbba00`).
4. **Çevrimdışı mod:** Önbellek bayat/boşsa ve ağ erişilemezse statik kur tablosuna düşer.

Çeviriler her zaman **TRY (Türk Lirası) üzerinden çapraz** yapılır:

```kotlin
convertToTry(amount, fromCurrency, rates)   // hedef → TRY
convertFromTry(amountInTry, toCurrency, rates) // TRY → hedef
```

Kur haritada yoksa çarpan `1.0` kabul edilir (dikkat: yanlış para birimi fiyatlarını şişirebilir).

---

## 5. Harcama Raporları (`ReportsFragment`)

Tek fragment iki modu destekler: `REGULAR` ve `ONETIME`.

- **Veri akışı:** `T()` → abonelik listesi (premium-kilitli kayıtlar elenir) → `S()` coroutine → `CurrencyService.getExchangeRates` → `R()` toplam hesap → `U()` render.
- **Toplam (`R()`):** Arşivlenmemiş aboneliklerin **aylık eşdeğeri** toplamı, varsayılan para birimine çevrilmiş:
  - `weekly × 4.33`, `daily × 30`, `yearly ÷ 12`, `monthly ÷ periodValue`
  - `one-time`: sadece başlangıç ayı içinde bulunulan ay ise tam fiyat, değilse 0
- **Normalizasyon (`U()`):** Seçili periyot (DAILY/WEEKLY/MONTHLY/YEARLY) başlık ve kategori kırılımını ölçekler.
- **Trend grafiği:** `SpendingTrendChartView` — son ≤36 ay, her zaman **aylık** bazda, güncel kur/fiyatla (tarihsel kur tutulmaz).
- **Kategori kırılımı:** `RecyclerView` + yüzde bazlı progress bar.

---

## 6. Bildirimler

- `NotificationScheduler`: her abonelik için `notifyDaysBefore` ve `notifyTime`'a göre `AlarmManager` alarmı kurar.
- `NotificationReceiver`: alarm tetiklenince bildirim gösterir.
- `BootReceiver`: cihaz yeniden başladığında alarmları yeniden kurar.

---

## 7. Premium & Mağaza Entegrasyonu

- `BillingManager`: Google Play Billing üzerinden premium abonelik satın alma/geri yükleme.
- `IntegrityHelper`: Play Integrity API ile lisans/premium durum doğrulaması.
- `PremiumActivity`: premium tanıtım ve satın alma ekranı.
- `isPremiumLocked()` aboneliklerde premium özellik kısıtlamalarını işaretler (raporlar bu kayıtları eler).

---

## 8. Streaming Fiyat Sistemi

- `app/src/main/assets/streaming_prices.json`: Netflix, Spotify, Apple Music, Amazon Prime Video için 20 ülke/bölge fiyatları + `supported_currencies` listeleri.
- `update_streaming_prices.py`: platformların resmi sitelerinden fiyat çeken güncelleme betiği.
- `.github/workflows/update_prices.yml`: zamanlanmış otomatik güncelleme (commit: `chore: auto-update streaming prices [skip ci]`).
- Detaylar: [STREAMING_SYSTEM_README.md](STREAMING_SYSTEM_README.md)

---

## 9. Lokalizasyon

- **20 dil:** `values` (EN) + 19 `values-*` dizini (tr, de, fr, it, es, pt, nl, sv, no, da, fi, pl, cs, az, ja, ko, th, ar, uk).
- Dil seçimi `LocaleHelper` + AppCompat `autoStoreLocales` ile yapılır; sistem dili desteklenen dillerden biriyse varsayılan olarak kullanılır.
- Arapça için RTL layout desteği (`supportsRtl`, `marginStart/End`).

---

## 10. Widget'lar

- `SubscriptionWidget`: tüm aktif aboneliklerin özeti.
- `SubscriptionOneTimeWidget`: yaklaşan tek seferlik ödemeler.
- İkisi de `AppWidgetProvider` + Glide (`AppWidgetTarget`) ile uzak logo/görsel yükleme destekler.

---

## 11. Bilinen Sınırlamalar & Teknik Borç

1. **Veritabanı yok:** `SharedPreferences` + JSON; büyük veri setlerinde performans riski → Room göçü planlanıyor.
2. **MVVM yok:** İş mantığı Activity/Fragment içinde → mimari refactor gerekli.
3. **Tarihsel kur/fiyat yok:** Trend grafiği güncel kur ve fiyatı geriye dönük uygular; zam yapılan abonelik geçmiş aylarda yeni fiyatla görünür.
4. **Arşiv proration yok:** Arşivlenen abonelik trend'de arşiv ayına kadar tam ay ücretiyle sayılır.
5. **Kur fallback `1.0`:** Tanınmayan para birimi TRY gibi sayılır.
6. **Test coverage düşük:** Birim/UI testleri sınırlı.

---

## 12. Derleme Bilgileri

| Özellik | Değer |
|---|---|
| `minSdk` | 24 (Android 7.0) |
| `targetSdk` / `compileSdk` | 36 |
| `versionName` / `versionCode` | `app/build.gradle` içinde tanımlı |
| Gradle wrapper | `gradlew` / `gradlew.bat` |
| İmzalama | `keystore/` (depoya dahil değil) |
