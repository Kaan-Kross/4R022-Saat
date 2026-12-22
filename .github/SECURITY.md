# Güvenlik Politikası / Security Policy

## Desteklenen sürümler / Supported versions
| Sürüm / Version | Destek / Supported |
|---|---|
| 3.0.0V (Alpha) | ✅ |
| 2.7.0V ve öncesi / and earlier | ❌ |

Güvenlik düzeltmeleri yalnızca en güncel sürüme yapılır. / Security fixes are applied to the latest release only.

## Bir güvenlik açığını nasıl bildirirsiniz / How to report a vulnerability
**Lütfen açığı herkese açık bir *issue*, *discussion* veya *pull request* ile bildirmeyin.**
*Please do not report vulnerabilities through public issues, discussions or pull requests.*

1. Deponun **Security** sekmesine gidin → **Report a vulnerability** (özel güvenlik bildirimi) düğmesini kullanın.
   *Open the repository's **Security** tab → **Report a vulnerability** (private reporting).*
2. Bildirime şunları ekleyin / Please include:
   - etkilenen sürüm ve işletim sistemi / affected version and operating system
   - adım adım yeniden üretme / step-by-step reproduction
   - beklenen ve gerçekleşen davranış, olası etki / expected vs. actual behavior and impact
   - mümkünse Ayarlar → Gelişmiş → Tanılama bilgileri çıktısı / the diagnostics output (Settings → Advanced) if possible

> Bu seçenek görünmüyorsa depo sahibi "Private vulnerability reporting" özelliğini henüz açmamıştır; bu durumda ayrıntı **içermeyen** bir issue açarak yalnızca "güvenlik bildirimi yapmak istiyorum" yazın, ayrıntıları özel kanalda paylaşırız.
> *If the option is missing, private reporting is not enabled yet: open an issue **without details** saying you have a security report, and details will be exchanged privately.*

## Süreç / Process
Bu proje tek kişi tarafından yürütülür; bildirimler **elinden geldiğince en kısa sürede** incelenir, kesin yanıt süresi taahhüdü verilmez.
Doğrulanan açıklar için düzeltme yayımlanır ve (isterseniz) bildirimi yapan kişi sürüm notlarında anılır; açık, düzeltme yayımlanana kadar gizli tutulur.
*This is a solo-maintained project: reports are reviewed as soon as possible, with no guaranteed response time. Confirmed issues are fixed and, if you wish, you are credited in the release notes.*

## Kapsam / Scope
Uygulama **çevrimdışı** çalışır (ağ bağlantısı kurmaz). Kapsamdaki başlıca alanlar:
- Yedek **ZIP içe aktarma** (yol geçişi, bozuk/kötü amaçlı arşiv) ve veri taşıma (2.7.0V → 3.0V)
- Özel **arka plan görseli** ve diğer kullanıcı dosyalarının işlenmesi
- Sistem başlangıcı kaydı (Windows kayıt defteri / Linux autostart / macOS LaunchAgent)
- Yerel veri bütünlüğü (alarm, etkinlik, ayarlar) ve tek örnek kilidi

Kapsam dışı: yerel makinede zaten yönetici/kök yetkisi gerektiren saldırılar, imzasız `.exe` için işletim sistemi uyarıları, üçüncü taraf bileşenlerin (Qt/PySide6, flag-icons) kendi açıkları (lütfen onlara bildirin; etkileniyorsak sürümü güncelleriz).
