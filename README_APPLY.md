# Sıralı PIN (Sequential PIN Sweep) Yaması — Pixie Dust Android NoRoot v1.0.10

Bu yama, uygulamadaki **tek denemelik Pixie Dust** akışına ek olarak
**sıralı PIN deneme** modunu ekler. Motor zaten uygulamanın içindeki
wifit3 kütüphanesinde (`WpsCampaign`) hazırdı; yama onu Android
köprüsüne ve arayüze bağlar.

**Dil:** Uygulama artık **yalnızca İngilizce**. Fransızca kaynak dosyası
silinir, sistemin dili Fransızca olsa bile uygulama İngilizce açılır,
Ayarlar'daki dil seçimi kaldırıldı.

## Temel aldığı sürüm

Fork: `rgomez31UAQ/Wps-Pixie-Dust_Android-NoRoot-APK`, tag **v1.0.10**
(commit `2e6298f9c97bd88dd6f4c736aeb413bbe7baf797`).
Kaynak kendini 1.0.9 (versionCode 10) olarak tanımlar; sorun değil.

## Yamayı uygulama (iki seçenek)

### Seçenek A — git apply (önerilen)

Repo kökünde:

```powershell
git apply sirali-pin.patch
```

### Seçenek B — dosyaları kopyalama

Zip içindeki `app/...` yollarını, repo kökündeki aynı yolların üzerine
kopyala. Ayrıca şu dosyayı **sil**:

```
app/src/main/res/values-fr/strings.xml
```

(`git apply` kullanıyorsan silme işlemi patch'in içinde, ayrıca bir şey yapmana gerek yok.)
Değişen dosyalar:

| Dosya | Ne değişti |
|---|---|
| `app/src/main/python/pixie_android/bridge.py` | `pin_sweep()` + `cancel_pin_sweep()` ve tek kartlık adaptör (lease/array/log) |
| `app/src/main/java/ma/pixiedust/app/core/Bridge.java` | `pinSweep()` + `cancelPinSweep()` |
| `app/src/main/java/ma/pixiedust/app/core/Repo.java` | `startPinSweep()`, ortak durdurmaya sweep iptali |
| `app/src/main/java/ma/pixiedust/app/core/Data.java` | `SweepOutcome` |
| `app/src/main/java/ma/pixiedust/app/core/Prefs.java` | `pinSweepMode` tercihi |
| `app/src/main/java/ma/pixiedust/app/ui/DetailsActivity.java` | Mod seçimi + ayrı onay metni |
| `app/src/main/java/ma/pixiedust/app/ui/AttackActivity.java` | `mode=sweep` ise taramayı başlat |
| `app/src/main/res/layout/activity_details.xml` | "Sequential PIN sweep" anahtarı |
| `app/src/main/java/ma/pixiedust/app/PixieApp.java` | Dili zorla İngilizce yapar |
| `app/src/main/java/ma/pixiedust/app/ui/SettingsActivity.java` | Dil seçimi kaldırıldı |
| `app/src/main/res/layout/activity_settings.xml` | Dil kartı kaldırıldı |
| `app/src/main/res/xml/locales_config.xml` | Yalnızca `en` kaldı |
| `app/src/main/res/values/strings.xml` | İngilizce metinler |
| `app/src/main/res/values-fr/strings.xml` | **SİLİNİR** (Fransızca kaldırıldı) |

## Derleme

Projenin kendi `README-BUILD.md` dosyasındaki şartlar aynen geçerli:
JDK 17+, Android SDK (platform 36), **Python 3.11** (Chaquopy için
zorunlu), `local.properties` içinde `sdk.dir=...`.

```powershell
.\gradlew.bat :app:assembleDebug      # hızlı test için debug
.\gradlew.bat :app:assembleRelease    # release (keystore.properties gerekir)
```

Çıktı: `app\build\outputs\apk\debug\app-debug.apk` (veya release yolu).
APK'yı telefona kur. Uygulama rootsuz USB OTG ile çalışır; desteklenen
USB Wi-Fi adaptörü (AR9271, RT3070/5370/5372/5572, RTL8812AU vb.) gerekir.

## Kullanım

1. Tarama yap, ağa dokun → Detay ekranı açılır.
2. **"Sequential PIN sweep"** anahtarını aç, Başlat'a bas, uyarıyı onayla.
3. Canlı günlükte `[sweep] ... progress=... ETA~...` satırları akar.
   Denenen PIN'ler günlükte **görünmez** (`********`); bulunan PIN/PSK,
   sonuç ekranında ve geçmişte çıkar.
4. Durdur (Stop): ilerleme kaydedilir. Aynı ağda anahtarı açık başlatırsan
   kaldığın yerden devam eder. Durum dosyası uygulama içi
   `files/wps_sweep/*.run` altında; uygulama verisini silersen sıfırlanır.

## Sıra ve sınırlar (dürüst notlar)

- Sıra: OUI fabrika PIN'leri + COMMON listesi → birinci yarı 0000–9999 →
  modem M5 dönerse o yarıyı kilitle → ikinci yarı 000–999 (checksum'lı).
  En fazla yaklaşık 11.000 canlı deneme.
- Her deneme taze bir association ile gider. Deneme başına süreye göre
  toplam **saatler** sürebilir. Motorun içinde lockout backoff var ama
  bazı modemler WPS'i tamamen kilitler (config error 15); gerekirse
  modemi yeniden başlatman gerekebilir.
- Sweep modunda satır içi (inline) PixieDust araması kapalı: Android'de
  güvenilir process pool yok. Pixie Dust modu aynen duruyor, önce onu dene.
- Bu yama burada derlenmedi ve cihazda test edilemedi (Android SDK ve
  donanım yok). Derleme sırasında hata alırsan ilk hata satırlarını gönder.
- Sadece kendi ağında veya yazılı izinle test ettiğin ağlarda kullan.
