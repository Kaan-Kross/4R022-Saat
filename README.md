<div align="center">

<img src="assets/icon.png" width="120" height="120" alt="4R022 SAAT Logo">

# 4R022 SAAT

**Profesyonel, siyah/bordo temalı, çok özellikli masaüstü saat uygulaması**

# 4R022 Saat — Changelog

All notable changes to **4R022 Saat** are documented in this file.

---

# 🇹🇷 Türkçe

## [3.0.0V] — Alpha

### Genel Bakış

**3.0.0V**, 4R022 Saat için kapsamlı bir yeniden yapılandırma ve büyük sürüm geçişidir. Arayüz, mimari, zaman yönetimi, veri bütünlüğü, build sistemi ve dağıtım süreçleri yenilenmiştir.

Uygulama Tkinter altyapısından PySide6'ya taşınmış ve modüler **Core + UI** mimarisi benimsenmiştir.

### ✨ Yeni Özellikler

#### Arayüz ve Kullanıcı Deneyimi
- PySide6 tabanlı tamamen yenilenmiş kullanıcı arayüzü.
- Kenar çubuğu tabanlı navigasyon sistemi.
- Özelleştirilebilir Ana Sayfa.
- 6 farklı tema desteği.
- Özel arka plan görseli desteği.
- Yapılandırılabilir animasyon ve performans seviyeleri.
- Gerçek ülke bayrakları.
- Çok dilli şehir ve ülke arama sistemi.
- Anında dil değiştirme desteği.

#### Dil Desteği
- Türkçe (TR)
- İngilizce (EN)
- Rusça (RU)
- Almanca (DE)
- Japonca (JA)

#### Alarm Sistemi
- Kalıcı alarm erteleme sistemi.
- Kaçırılan alarm bildirimleri.
- "Bugün için kapat" seçeneğini geri alma.
- Alarm sıralama sistemi.

#### Zamanlayıcı ve Kronometre
- Eşzamanlı birden fazla zamanlayıcı.
- Zamanlayıcı profilleri.
- Otomatik tekrar özelliği.
- Kronometre tur geçmişi.
- En hızlı ve en yavaş tur analizi.

#### Takvim
- Aylık, haftalık ve günlük takvim görünümleri.
- Kategori bazlı etkinlik yönetimi.
- Etkinlik arama sistemi.
- Etkinlik geri sayımı.
- Tamamlanan etkinliklerin takibi.
- Önceden hatırlatma sistemi.

#### Sistem Özellikleri
- İnternet bağlantısı gerektirmeyen gün doğumu ve gün batımı hesaplamaları.
- Tam ekran saat modu.
- Yedekleme ve geri yükleme sistemi.
- Tanılama (Diagnostics) paneli.
- Tek örnek (Single Instance) koruması.

### 🚀 İyileştirmeler

#### Core Mimarisi
- Uygulama mimarisi tamamen yeniden yapılandırıldı.
- Tkinter altyapısından PySide6'ya geçildi.
- Tek dosyalı yapıdan modüler Core + UI mimarisine geçildi.
- Sistem bileşenleri daha sürdürülebilir ve genişletilebilir hale getirildi.

#### Alarm ve Zaman Yönetimi
- Alarm tetikleme mekanizması UI bağımlılığından ayrıldı.
- Zamanlayıcı hesaplamaları `monotonic` ve duvar saati tabanlı yöntemlerle yeniden düzenlendi.
- Sistem uyku durumu ve saat değişikliklerine karşı davranışlar iyileştirildi.

#### Veri Bütünlüğü
- Veri yönetimi yeniden yapılandırıldı.
- Dosya bazlı atomik yazma sistemi uygulandı.
- Otomatik `.bak` yedekleme mekanizması eklendi.
- Bozuk veri dosyaları için karantina mekanizması oluşturuldu.
- Eski sürüm verilerinin aktarımı kayıt bazlı doğrulamayla güvenli hale getirildi.

### 🛠️ Düzeltilen Hatalar

#### Alarm ve Zamanlayıcı
- **Alarm atlama sorunu:** UI yoğunluğu nedeniyle alarmın tetiklenmemesi giderildi. Alarm mekanizması artık UI'dan bağımsız bir worker üzerinde çalışıyor.
- Saniye bazlı eksiltmeden kaynaklanan zamanlayıcı sapmaları giderildi.
- Alarm penceresindeki etiket ve renk tutarsızlıkları giderildi.
- Görev çubuğu görsel artefaktlarına neden olabilecek pencere yapılandırmaları kaldırıldı.
- Uygulama yeniden başlatıldığında alarm erteleme verilerinin kaybolması sorunu giderildi.
- `os._exit` kaldırılarak temiz kapanış mekanizmasına geçildi.

#### Build ve Paketleme
- Self-test'in konsol tabanlı uygulama davranışına bağımlılığı giderildi.
- `tzdata` bağımlılığı paketleme sürecine açıkça dahil edildi.
- Pillow olmadan macOS PNG ikon derleme hatası giderildi.
- macOS için otomatik `.icns` üretimi ve `.app` paketleme desteği eklendi.
- PEP 668 uyumluluğu için izole sanal ortam kullanıldı.
- Linux üzerinde eksik `libxcb-cursor0` için build uyarısı eklendi.
- Windows executable dosyasına sürüm, şirket ve telif bilgileri eklendi.
- Gereksiz Qt çeviri dosyalarının pakete dahil edilmesi önlendi.
- Sembolik bağlantıların paketleme sırasında iki kez sayılması sorunu giderildi.

#### Test Süreçleri
- Self-test kapsamı 10 ayrıntılı kontrole genişletildi.
- `--version` parametresi eklendi.
- CI ve build iş akışları `build.py` altında birleştirildi.
- Build doğrulama süreçleri iyileştirildi.

### ⚙️ Build Sistemi

#### Otomatik Derleme
- `Build/build.bat` üzerinden tek tıkla otomatik derleme.
- Python'un otomatik tespiti.
- İzole `.venv-build` ortamının oluşturulması.
- Build bağımlılıklarının otomatik kurulumu.
- Çeviri dosyalarının otomatik oluşturulması.
- Asset doğrulaması.
- Otomatik test çalıştırma.
- PyInstaller ile uygulama paketleme.
- Paketlenmiş uygulama üzerinde otomatik self-test.
- ZIP arşivi ve SHA-256 checksum üretimi.

#### Build Arayüzü
- 4R022 temalı terminal arayüzü.
- Adım bazlı ilerleme göstergesi (`[n/10]`).
- Canlı spinner ve son günlük satırı.
- İşlem sürelerinin gösterimi.
- Build özeti.
- Hata durumunda günlük kayıtları ve çözüm önerileri.
- Unicode ve Türkçe karakter desteği (`chcp 65001`).
- `--ci` ve `--plain` modları.

#### Build Profilleri ve Parametreler
- Hızlı test profili (~20 saniye).
- Tam test profili (~40 saniye).
- `--full-tests`
- `--skip-tests`
- `--clean`
- `--open`
- `--headless`
- `--ci`
- `--plain`

### 📦 Dağıtım ve Paketleme
- Varsayılan olarak tek dosyalı executable üretimi.
- Windows için `4R022_Saat.exe` üretimi.
- İsteğe bağlı klasör tabanlı paketleme (`--onedir`).
- macOS `.app` paketleme desteği.
- ZIP ve SHA-256 checksum dosyaları `dist/release/` altında oluşturulur.
- Çıktı dizini `--out DIRECTORY` parametresiyle özelleştirilebilir.
- Paket doğrulaması konsol executable'ına bağımlı olmaktan çıkarıldı.
- Self-test sonuçları `--selftest-out FILE` parametresiyle dosyaya yazılır.
- PyInstaller ≥ 6.9 için `PYINSTALLER_RESET_ENVIRONMENT` desteği eklendi.

### 🗂️ Depo ve Geliştirme
- `Build/` kaynak klasörü ile `build/` çıktı klasörü arasındaki isim çakışması giderildi.
- Geçici build dosyaları için `.build/` dizini kullanılmaya başlandı.
- ZIP ve checksum çıktıları uygulama kaynaklarından ayrıldı.
- Build giriş noktası `Build/build.bat` olarak standartlaştırıldı.
- `requirements-build.txt`, `Build/` dizinine taşındı.
- `LICENSE`, `LICENSE.md` olarak yeniden adlandırıldı.
- `docs/` klasörü kaldırılarak build dokümantasyonu README'ye taşındı.

#### GitHub Repository İyileştirmeleri
- `.gitattributes` eklendi.
- `.editorconfig` eklendi.
- Dependabot entegrasyonu eklendi.
- `SECURITY.md` eklendi.
- `CONTRIBUTING.md` eklendi.
- `CODE_OF_CONDUCT.md` eklendi.
- Pull Request şablonu oluşturuldu.
- Bug Report ve Feature Request issue şablonları eklendi.

#### CI/CD
- 3 işletim sistemi üzerinde CI desteği.
- Python 3.11 ve Python 3.12 test matrisleri.
- Salt okunur CI izinleri.
- Git etiketi üzerinden otomatik GitHub Release oluşturma.
- Release paketlerine executable, ZIP ve SHA-256 dosyalarının eklenmesi.

### 📈 Performans
- Test altyapısı optimize edildi.
- Kapatılan pencerelerin gerçekten yok edilmesi sağlandı.
- Stil güncellemelerinden kaynaklanan gereksiz widget işlemleri azaltıldı.
- 130 testin tek süreçte yaklaşık 33 saniyede çalışması sağlandı.
- Takvim etkinlik tarihi ayrıştırması önbelleğe alındı.
- 3000 etkinlik içeren ay görünümünün işlem süresi yaklaşık 0,51 saniyeden 0,04 saniyeye düşürüldü.

### 🔍 Kalite Güvencesi
- Windows Qt `offscreen` yazı tipi veritabanı sınırlaması ele alındı.
- İlgili testler offscreen ortamında atlanırken gerçek platformda zorunlu tutuldu.
- Linux üzerinde boş `FONTCONFIG_FILE` kullanılarak sınırlama simüle edildi.
- Build testlerinde `-x` yerine `--maxfail=10` kullanıldı.
- Başarısız testlerin adları hata bildirimlerinde listelenmeye başlandı.
- Windows'a özgü `ctypes` çağrılarına açık imzalar eklendi.
- Test paketindeki sandbox yolu kaldırıldı.
- Lisans bütünlüğü SHA-256 özeti üzerinden denetlenmeye başlandı.

### ❌ Kaldırılanlar
- Teşekkür bölümü kaldırıldı (şartname md. 13).
- `pystray` bağımlılığı kaldırıldı.
- `pillow` bağımlılığı kaldırıldı.
- `plyer` bağımlılığı kaldırıldı.
- Ayrı konsol executable üretimi kaldırıldı.
- Kök dizindeki `BUILD.bat` kaldırıldı.
- Eski `docs/` dizini kaldırıldı.

### 🔄 Veri Aktarımı
- 2.7.0V sürümüne ait veriler ilk açılışta otomatik olarak yedeklenir.
- Eski veriler kayıt bazlı doğrulama yöntemiyle yeni veri yapısına aktarılır.
- Eski sürüm veri dosyaları aktarım sırasında değiştirilmez.

---

# 🇬🇧 English

## [3.0.0V] — Alpha

### Overview

**3.0.0V** represents a major architectural overhaul and version transition for 4R022 Saat. The user interface, architecture, time management, data integrity, build system, and distribution workflow have been redesigned.

The application has migrated from Tkinter to PySide6 and adopted a modular **Core + UI** architecture.

### ✨ Added

#### User Interface & Experience
- Completely redesigned PySide6-based user interface.
- Sidebar-based navigation system.
- Customizable Home Page.
- Support for 6 different themes.
- Custom background image support.
- Configurable animation and performance levels.
- Real country flags.
- Multilingual city and country search system.
- Instant language switching.

#### Localization
- Turkish (TR)
- English (EN)
- Russian (RU)
- German (DE)
- Japanese (JA)

#### Alarm System
- Persistent alarm snoozing.
- Missed alarm notifications.
- Undo functionality for the "Disable for Today" option.
- Alarm sorting system.

#### Timer & Stopwatch
- Multiple simultaneous timers.
- Timer profiles.
- Automatic repeat functionality.
- Stopwatch lap history.
- Fastest and slowest lap analysis.

#### Calendar
- Monthly, weekly, and daily calendar views.
- Category-based event management.
- Event search functionality.
- Event countdowns.
- Completed event tracking.
- Advance reminders.

#### System Features
- Offline sunrise and sunset calculations.
- Full-screen clock mode.
- Backup and restore system.
- Diagnostics panel.
- Single-instance protection.

### 🚀 Improvements

#### Core Architecture
- Completely restructured application architecture.
- Migrated from Tkinter to PySide6.
- Transitioned from a monolithic structure to a modular Core + UI architecture.
- Improved maintainability and extensibility of system components.

#### Alarm & Time Management
- Decoupled alarm triggering from UI dependencies.
- Reworked timer calculations using `monotonic` and wall-clock time.
- Improved behavior during system sleep and clock changes.

#### Data Integrity
- Restructured data management.
- Implemented file-based atomic write operations.
- Added automatic `.bak` backup mechanisms.
- Introduced quarantine handling for corrupted data files.
- Improved legacy data migration through record-level validation.

### 🛠️ Fixed

#### Alarm & Timer
- **Missed alarm issue:** Fixed alarms failing to trigger when the UI was busy. The alarm mechanism now runs in a UI-independent worker.
- Fixed timer drift caused by second-by-second decrement calculations.
- Resolved label and color inconsistencies in alarm windows.
- Removed window configurations potentially responsible for taskbar visual artifacts.
- Fixed alarm snooze data loss after application restarts.
- Removed `os._exit` in favor of a clean shutdown mechanism.

#### Build & Packaging
- Fixed self-test execution relying on console-based application behavior.
- Explicitly included the `tzdata` dependency in the packaging process.
- Fixed macOS build failures caused by PNG icons without Pillow.
- Added automatic `.icns` generation and `.app` packaging support for macOS.
- Implemented isolated virtual environments for PEP 668 compliance.
- Added build-time warnings for missing `libxcb-cursor0` on Linux.
- Embedded version, company, and copyright information into Windows executables.
- Prevented unnecessary Qt translation files from being included in packages.
- Fixed duplicate counting of symbolic links during packaging.

#### Testing
- Expanded self-test coverage to 10 detailed checks.
- Added the `--version` parameter.
- Consolidated CI and build workflows under `build.py`.
- Improved build validation procedures.

### ⚙️ Build System

#### Automated Build
- One-click automated build through `Build/build.bat`.
- Automatic Python detection.
- Automatic creation of the isolated `.venv-build` environment.
- Automatic installation of build dependencies.
- Automatic generation of translation files.
- Asset validation.
- Automated test execution.
- Application packaging with PyInstaller.
- Automated self-testing of the packaged application.
- ZIP archive and SHA-256 checksum generation.

#### Build Interface
- 4R022-themed terminal interface.
- Step-based progress indicator (`[n/10]`).
- Live spinner and latest log output.
- Execution time tracking.
- Build summary.
- Error logs and troubleshooting suggestions.
- Unicode and Turkish character support (`chcp 65001`).
- `--ci` and `--plain` modes.

#### Build Profiles & Options
- Fast test profile (~20 seconds).
- Full test profile (~40 seconds).
- `--full-tests`
- `--skip-tests`
- `--clean`
- `--open`
- `--headless`
- `--ci`
- `--plain`

### 📦 Distribution & Packaging
- Default packaging configured to generate a single-file executable.
- Windows executable generation: `4R022_Saat.exe`.
- Optional directory-based packaging (`--onedir`).
- macOS `.app` packaging support.
- ZIP archives and SHA-256 checksum files generated under `dist/release/`.
- Output directory can be customized using `--out DIRECTORY`.
- Package validation no longer depends on a console executable.
- Self-test results are written to a file using `--selftest-out FILE`.
- Added `PYINSTALLER_RESET_ENVIRONMENT` support for PyInstaller ≥ 6.9.

### 🗂️ Repository & Development
- Resolved the naming conflict between the `Build/` source directory and the `build/` output directory.
- Introduced `.build/` for temporary build files.
- Separated ZIP and checksum outputs from application sources.
- Standardized the build entry point as `Build/build.bat`.
- Moved `requirements-build.txt` into the `Build/` directory.
- Renamed `LICENSE` to `LICENSE.md`.
- Removed the `docs/` directory and moved build documentation to the README.

#### GitHub Repository Improvements
- Added `.gitattributes`.
- Added `.editorconfig`.
- Integrated Dependabot.
- Added `SECURITY.md`.
- Added `CONTRIBUTING.md`.
- Added `CODE_OF_CONDUCT.md`.
- Added a Pull Request template.
- Added Bug Report and Feature Request issue templates.

#### CI/CD
- CI support across 3 operating systems.
- Python 3.11 and Python 3.12 test matrices.
- Read-only CI permissions.
- Automated GitHub Releases triggered by Git tags.
- Release assets include executables, ZIP archives, and SHA-256 checksum files.

### 📈 Performance
- Optimized the testing infrastructure.
- Ensured closed windows are properly destroyed.
- Reduced unnecessary widget processing caused by application-wide style updates.
- Enabled all 130 tests to run in a single process in approximately 33 seconds.
- Cached calendar event date parsing.
- Reduced monthly calendar rendering time with 3,000 events from approximately 0.51 seconds to 0.04 seconds.

### 🔍 Quality Assurance
- Addressed Qt `offscreen` font database limitations on Windows.
- Tests affected by the limitation are skipped in offscreen environments while remaining mandatory on actual platforms.
- Simulated font database limitations on Linux using an empty `FONTCONFIG_FILE`.
- Replaced `-x` with `--maxfail=10` in build tests.
- Failure notifications now list the names of failed tests.
- Added explicit signatures to Windows-specific `ctypes` calls.
- Removed sandbox paths from the test suite.
- License integrity is verified using a SHA-256 digest.

### ❌ Removed
- Removed the acknowledgments section (Specification Section 13).
- Removed the `pystray` dependency.
- Removed the `pillow` dependency.
- Removed the `plyer` dependency.
- Removed separate console executable generation.
- Removed the root-level `BUILD.bat`.
- Removed the legacy `docs/` directory.

### 🔄 Migration
- Data from version 2.7.0V is automatically backed up on first launch.
- Legacy data is migrated using record-level validation.
- Original legacy data files remain unchanged during migration.

---

**Release Status:** Alpha  
**Version:** 3.0.0V  
**Project:** 4R022 Saat


Windows • Linux • macOS

[![Sürüm](https://img.shields.io/badge/sürüm-2.0V-c9284c?style=flat-square)](CHANGELOG.md)
[![Lisans](https://img.shields.io/badge/lisans-Özel%20Mülkiyet-7a1230?style=flat-square)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.10%2B-1a1013?style=flat-square)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-0d0708?style=flat-square)]()

[Özellikler](#-özellikler) •
[Ekran Görüntüleri](#-ekran-görüntüleri) •
[Kurulum](#-kurulum) •
[Kullanım](#-kullanım-kılavuzu) •
[Derleme](#-windows-exe-derleme) •
[SSS](#-sık-sorulan-sorular) •
[Lisans](#-lisans)

</div>

---

## 📖 Hakkında

**4R022 SAAT**, 4R022 markasının ikinci projesi olarak geliştirilmiş,
günlük hayatta gerçekten kullanılabilecek, profesyonel görünümlü bir
masaüstü saat uygulamasıdır. Tek bir Python dosyası üzerine inşa
edilmiş olup harici bir kütüphane gerekmeden (yalnızca standart
kütüphane ile) çalışır; isteğe bağlı birkaç kütüphane ile de sistem
tepsisi ve masaüstü bildirimleri gibi ek yeteneklere kavuşur.

Yerel saat, dünya saatleri, kronometre, zamanlayıcı, alarm sistemi ve
tam özellikli bir takvimi tek bir çatı altında toplar.

> 🇬🇧 **English speakers:** The app has full built-in English support —
> switch languages anytime from **Settings → Language**. This README
> is written in Turkish as it is the project's primary language, but
> the application UI itself is fully bilingual (TR/EN).

---

## ✨ Özellikler

### 🏠 Ana Sayfa
- Büyük, canlı güncellenen yerel saat ve tarih gösterimi
- Favori şehirlerin kart görünümünde anlık saatleri

### 🌍 Bölgesel Saat
- 50'den fazla ülke ve şehir
- Anlık arama (Türkçe karakter duyarsız arama desteği)
- Tek tıkla favorilere ekleme/kaldırma

### 📅 Takvim
- Yıllarca / aylarca sınırsız gezinme
- Geçmiş veya gelecekteki **herhangi bir güne** saatli etkinlik ekleme
- Etkinlik bazlı hatırlatma açma/kapama
- "Yaklaşan Etkinlikler" listesi
- Etkinliği olan günlerde görsel işaretleyici

### ⏱️ Kronometre
- Salise hassasiyetinde ölçüm
- Tur (lap) kaydı ve listesi
- Çalışırken belirgin nabız animasyonu

### ⏳ Zamanlayıcı / Geri Sayım
- Saat / dakika / saniye ayarlanabilir giriş
- Dairesel ilerleme göstergesi (progress ring)
- Süre dolunca sesli + görsel uyarı

### ⏰ Alarm Sistemi
- Sınırsız sayıda alarm
- Haftanın günlerine göre tekrar (tam gün adlarıyla, dikey seçim listesi)
- Etiketleme, erteleme (5 dakika snooze), aç/kapa anahtarı

### ⚙️ Ayarlar
- Türkçe / İngilizce anlık dil değişimi
- Arka planda çalışma (sistem tepsisi) aç/kapa
- İşletim sistemi bildirimleri aç/kapa
- Ayar ve log klasörlerini tek tıkla açma
- Marka / kurucu / sürüm / platform bilgisi

### 🖥️ Arka Planda Çalışma ve Bildirimler
- Pencere kapatıldığında sistem tepsisinde çalışmaya devam edebilme
- Tepsi simgesinin ipucunda **3 favori şehrin canlı saatleri**
- Alarm, etkinlik ve zamanlayıcı bildirimleri için yerel işletim
  sistemi bildirimleri (Windows / Linux / macOS)

### 🎨 Tasarım
- Siyah / bordo (maroon) profesyonel renk teması
- Özel çizilmiş, basınç ve geçiş animasyonlu butonlar
- Kenar çubuğunda yumuşak kayan seçim göstergesi
- Sayfa geçişlerinde kayma (slide) animasyonu
- Markalı splash (açılış) ekranı ve yumuşak kapanış animasyonu
- Görünür kaydırma çubuğu yok — temiz, modern fare tekerleği kaydırması

---

## 📸 Ekran Görüntüleri

<table>
<tr>
<td width="50%"><img src="assets/screenshots/home.png" alt="Ana Sayfa"><br><div align="center"><sub>Ana Sayfa — Yerel saat ve favori şehirler</sub></div></td>
<td width="50%"><img src="assets/screenshots/world_clock.png" alt="Bölgesel Saat"><br><div align="center"><sub>Bölgesel Saat — Arama ve favoriler</sub></div></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/calendar.png" alt="Takvim"><br><div align="center"><sub>Takvim — Sınırsız gezinme ve etkinlikler</sub></div></td>
<td width="50%"><img src="assets/screenshots/event_dialog.png" alt="Etkinlik Ekleme"><br><div align="center"><sub>Yeni etkinlik ekleme penceresi</sub></div></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/stopwatch.png" alt="Kronometre"><br><div align="center"><sub>Kronometre — Çalışırken nabız animasyonu</sub></div></td>
<td width="50%"><img src="assets/screenshots/timer.png" alt="Zamanlayıcı"><br><div align="center"><sub>Zamanlayıcı — Dairesel ilerleme göstergesi</sub></div></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/alarm_dialog.png" alt="Alarm Ekleme"><br><div align="center"><sub>Alarm ekleme — Tam gün adlı seçim butonları</sub></div></td>
<td width="50%"><img src="assets/screenshots/settings.png" alt="Ayarlar"><br><div align="center"><sub>Ayarlar — Dil, tepsi, bildirimler, depolama</sub></div></td>
</tr>
</table>

---

## 🚀 Kurulum

### Seçenek A — Hazır Windows `.exe` ile (önerilen, kurulum gerektirmez)

1. Bu deponun [Releases](../../releases) sayfasından en güncel
   `4R022_Saat.exe` dosyasını indirin.
2. İndirilen dosyaya çift tıklayın. Python kurulu olmasına gerek yoktur.

> `.exe` dosyaları bu depodaki GitHub Actions iş akışı tarafından her
> sürümde otomatik olarak, gerçek bir Windows ortamında derlenir (bkz.
> [`.github/workflows/build-windows.yml`](.github/workflows/build-windows.yml)).

### Seçenek B — Python kaynak kodundan çalıştırma (Windows / Linux / macOS)

**Gereksinimler:** Python 3.10 veya üzeri.

```bash
# Depoyu indirin
git clone https://github.com/<kullanici-adiniz>/4r022-saat.git
cd 4r022-saat

# (Opsiyonel ama önerilir) Sanal ortam oluşturun
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux / macOS:
source .venv/bin/activate

# İsteğe bağlı özellikler (sistem tepsisi + bildirimler + otomatik
# yaz/kış saati tespiti) için — requirements.txt depo kök dizinindedir:
pip install -r requirements.txt

# Uygulama kaynağı Main/ klasöründedir; assets/ klasörünü otomatik
# olarak bir üst dizinde (depo kökünde) bulur
cd Main
python 4R022_Saat.py
```

> `requirements.txt` içindeki `pystray`, `pillow`, `plyer` ve `tzdata`
> kütüphaneleri **isteğe bağlıdır**. Kurulu değilse uygulama sorunsuz
> çalışmaya devam eder; yalnızca "arka planda çalışma", "sistem
> bildirimleri" ve "otomatik yaz/kış saati (DST) tespiti" özellikleri
> Ayarlar sayfasında otomatik olarak devre dışı görünür (Bölgesel Saat
> bu durumda sabit UTC farklarına düşer).

---

## 📘 Kullanım Kılavuzu

### İlk Açılış
Uygulama açılırken kısa bir markalı splash ekranı gösterilir, ardından
ana pencere yumuşak bir geçişle açılır. Varsayılan dil Türkçe'dir;
**Ayarlar → Dil / Language** üzerinden İngilizce'ye anında geçilebilir.

### Gezinme
Sol kenar çubuğundaki simgelere tıklayarak sayfalar arasında geçiş
yapabilirsiniz: **Ana Sayfa, Bölgesel Saat, Takvim, Kronometre,
Zamanlayıcı, Alarm, Ayarlar.**

### Favori Şehir Ekleme
**Bölgesel Saat** sayfasında istediğiniz şehri arayın ve
**"Favorilere Ekle"** butonuna basın. Favori şehirler hem Ana
Sayfa'da hem de (etkinleştirdiyseniz) sistem tepsisi ipucunda
(ilk 3 tanesi) görünür.

### Takvime Etkinlik Ekleme
1. **Takvim** sayfasında `‹ ›` ile ay, `« »` ile yıl arasında gezinin.
2. Etkinlik eklemek istediğiniz güne tıklayın.
3. **"+ Etkinlik Ekle"** butonuna basıp başlık ve saat girin.
4. **"Hatırlat"** anahtarını açık bırakırsanız, o tarih/saat geldiğinde
   hem uygulama içi bir pencere hem de (etkinse) bir işletim sistemi
   bildirimi alırsınız.

### Alarm Kurma
**Alarm** sayfasında **"+ Alarm Ekle"** ile yeni bir alarm
oluşturabilir; saatini ayarlayıp, tekrar etmesini istediğiniz günleri
(tam adlarıyla listelenen) seçebilirsiniz. Gün seçilmezse alarm yalnızca
bir kez çalar ve otomatik olarak kapanır.

### Arka Planda Çalışma
**Ayarlar → Arka Planda Çalışma** anahtarını açtığınızda, pencereyi
kapat (X) tuşuna bastığınızda uygulama tamamen kapanmaz; sistem
tepsisinde simgesiyle çalışmaya devam eder. Tepsi simgesine
**sol tıklayarak** pencereyi tekrar açabilir, **sağ tıklayarak** menüden
**"Çıkış"** seçeneğiyle uygulamayı tamamen kapatabilirsiniz.

### Verileriniz Nerede Saklanıyor?
Tüm ayarlarınız, alarmlarınız ve etkinlikleriniz bilgisayarınızda
yerel olarak, aşağıdaki klasörde saklanır (Ayarlar sayfasından tek
tıkla açılabilir):

```
Windows:  C:\Users\<KullanıcıAdınız>\.4r022_saat\
Linux/Mac: ~/.4r022_saat/
    ├── json/config.json   → ayarlar, favoriler, alarmlar, etkinlikler
    └── logs/uygulama.log  → çalışma günlüğü (log)
```

---

## 🛠️ Windows `.exe` Derleme

Kendi bilgisayarınızda derlemek isterseniz üç yöntem vardır:

### 1) Otomatik — GitHub Actions (önerilen)
Bu depoyu fork'layıp `main` dalına push yaptığınızda veya `v` ile
başlayan bir etiket (ör. `v2.7.0V`) oluşturduğunuzda, GitHub kendi
Windows sunucusunda otomatik olarak derleme yapar ve `.exe` dosyasını
**Actions → Artifacts** bölümünde (etiketli sürümlerde ayrıca
**Releases** bölümünde) sizin için hazırlar. Yerel bir Windows
makineye ihtiyacınız yoktur.

### 2) Yerel — Windows'ta `build.bat`
```
cd Build
build.bat
```
dosyasına çift tıklamanız yeterlidir. Gerekli paketleri otomatik
kurar ve `Build\dist\4R022_Saat.exe` dosyasını oluşturur.

### 3) Yerel — Linux / macOS'ta `build.sh`
```bash
cd Build
chmod +x build.sh
./build.sh
```

Her iki yöntem de aynı [`Build/4R022_Saat.spec`](Build/4R022_Saat.spec)
dosyasını kullanır; bu dosya `Main/` klasöründeki uygulama kaynağını,
simgesini (`assets/icon.ico`) ve tüm kaynak dosyalarını otomatik
olarak paketler.

---

## 📁 Proje Yapısı

```
4r022-saat/
├── Main/                        # Uygulama kaynağı
│   └── 4R022_Saat.py            # Ana uygulama (tek dosya)
├── assets/                      # Kaynaklar (Main/ ve Build/ ile kardeş klasör)
│   ├── icon.ico / icon.png      # Pencere/görev çubuğu + sistem tepsisi simgesi (opak)
│   ├── icon_transparent.png     # Kenar çubuğu simgesi (şeffaf, "4R022" yazısının yanında)
│   ├── icon_full.png            # Tam marka görseli (açılış ekranı)
│   └── screenshots/             # README ekran görüntüleri
├── Build/                       # Derleme (PyInstaller) araçları ve çıktıları
│   ├── 4R022_Saat.spec          # PyInstaller derleme tanımı
│   ├── build.bat / build.sh     # Yerel derleme betikleri
│   └── dist/ , work/            # Derleme çıktıları (git'e dahil değil)
├── .github/workflows/
│   ├── build-windows.yml        # Otomatik Windows .exe derleme (CI)
│   └── lint-and-smoke.yml       # Sözdizimi + Linux derleme + çalışma testi (CI)
├── requirements.txt              # İsteğe bağlı bağımlılıklar
├── LICENSE                       # Özel mülkiyet lisansı (TR/EN)
├── CHANGELOG.md                  # Sürüm geçmişi (v1.0 → v2.7.0V)
├── .gitignore
└── README.md                     # Bu dosya
```

---

## ❓ Sık Sorulan Sorular

**Uygulama internet bağlantısı gerektiriyor mu?**
Hayır. Tüm saat hesaplamaları yerel olarak yapılır, herhangi bir
sunucuya bağlanılmaz.

**Dünya saatleri yaz saati uygulamasını (DST) dikkate alıyor mu?**
Evet. `tzdata` paketi kuruluysa (hazır `.exe` sürümünde zaten
dahildir) her ülkenin UTC farkı gerçek zaman dilimi kurallarına göre
otomatik hesaplanır ve yaz/kış saati geçişlerinde kendiliğinden
güncellenir. `tzdata` kurulu değilse (yalnızca kaynak koddan, bazı
Windows Python kurulumlarında olabilir) sabit UTC farklarına
düşülür.

**"Arka Planda Çalışma" seçeneği neden gri (devre dışı) görünüyor?**
Bu özellik `pystray` ve `pillow` kütüphanelerini gerektirir. Kaynak
koddan çalıştırıyorsanız depo kök dizininde `pip install -r
requirements.txt` komutunu çalıştırmanız yeterlidir. Hazır `.exe`
sürümünde bu kütüphaneler zaten pakete dahildir.

**Bildirimlerde uygulama adı yerine "Python" görünüyor.**
Bu, yalnızca `python 4R022_Saat.py` komutuyla (Main/ klasöründen),
paketlenmemiş halde
çalıştırıldığında bazı işletim sistemlerinde ortaya çıkabilecek bir
görünüm sorunudur — bildirim başlığı yine de her zaman "4R022 SAAT"
ile başlar. Sorunu tamamen ortadan kaldırmak için hazır `.exe`
sürümünü kullanmanız yeterlidir.

---

## 🙏 Teşekkürler

4R022 SAAT, markamızın **ikinci projesidir**. Bu projeye gösterdiğiniz
yoğun ilgi ve 4R022'yi tercih ettiğiniz için içtenlikle teşekkür
ederiz. Her geri bildirim bizim için değerlidir ve uygulamayı sizin
için geliştirmeye devam edeceğiz. Bu teşekkür notunu uygulamanın
**Ayarlar → Hakkımızda** bölümünde de bulabilirsiniz.

---

## 📄 Lisans

Bu proje **özel mülkiyet (proprietary)** bir lisans ile korunmaktadır.
Yazılımın kaynak kodu veya derlenmiş hali **tersine mühendisliğe tabi
tutulamaz, kopyalanamaz, değiştirilemez veya izinsiz olarak
başka bir yerde paylaşılamaz/dağıtılamaz.** Ayrıntılar için
[LICENSE](LICENSE) dosyasına bakınız.

**Marka:** 4R022
**Kurucu:** Kaan Kross
**Telif Hakkı:** © 2026 Kaan Kross / 4R022 — Tüm hakları saklıdır.

<div align="center">
<sub>4R022 SAAT ile zamanınızı profesyonelce yönetin. ⏱️</sub>
</div>

<br>

---

<br>

<div align="center">

# 🇬🇧 English Version

</div>

<div align="center">

<img src="assets/icon.png" width="120" height="120" alt="4R022 SAAT Logo">

# 4R022 SAAT

**A professional, black/maroon themed, feature-rich desktop clock application**

Windows • Linux • macOS

[![Version](https://img.shields.io/badge/version-2.0V-c9284c?style=flat-square)](CHANGELOG.md)
[![License](https://img.shields.io/badge/license-Proprietary-7a1230?style=flat-square)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.10%2B-1a1013?style=flat-square)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-0d0708?style=flat-square)]()

[Features](#-features) •
[Screenshots](#-screenshots) •
[Installation](#-installation) •
[Usage](#-usage-guide) •
[Building](#-building-the-windows-exe) •
[FAQ](#-faq) •
[License](#-license-1)

</div>

---

## 📖 About

**4R022 SAAT** ("SAAT" means "clock/watch" in Turkish) is the second
project from the 4R022 brand — a professional-looking desktop clock
app built for genuine everyday use. It's built as a single Python
file that runs with **no external dependencies** (standard library
only); a few optional libraries unlock extra capabilities such as
system tray support and desktop notifications.

It brings together local time, world clocks, a stopwatch, a timer, a
full alarm system, and a full-featured calendar — all under one roof.

> The application UI itself is **fully bilingual** — switch between
> Turkish and English anytime from **Settings → Language**. This
> section is an English translation of the README above for
> international readers browsing this repository.

---

## ✨ Features

### 🏠 Home
- Large, live-updating local time and date display
- Favorite cities shown as live-updating cards

### 🌍 World Clock
- 50+ countries and cities
- Instant search (accent-insensitive, works with plain ASCII too)
- One-click add/remove favorites

### 📅 Calendar
- Unlimited navigation across years and months
- Add timed events to **any** day, past or future
- Per-event reminder toggle
- "Upcoming Events" list
- Visual marker on days that have events

### ⏱️ Stopwatch
- Centisecond precision
- Lap recording and list
- Clearly visible pulse animation while running

### ⏳ Timer / Countdown
- Adjustable hours / minutes / seconds input
- Circular progress ring
- Sound + visual alert when time is up

### ⏰ Alarm System
- Unlimited alarms
- Repeat by day of week (full day names, vertical selection list)
- Labels, snooze (5 minutes), enable/disable toggle

### ⚙️ Settings
- Instant Turkish / English language switch
- Run in background (system tray) on/off
- OS notifications on/off
- One-click access to config and log folders
- Brand / founder / version / platform info

### 🖥️ Background Running & Notifications
- Keep running in the system tray when the window is closed
- Tray icon tooltip shows **3 favorite cities' live times**
- Native OS notifications (Windows / Linux / macOS) for alarms,
  events, and timer completion

### 🎨 Design
- Professional black/maroon color theme
- Custom-drawn buttons with hover and press animations
- Smoothly sliding selection indicator in the sidebar
- Slide transition animation between pages
- Branded splash screen (fade-in/fade-out) and a smooth closing animation
- No visible scrollbars — clean, modern mouse-wheel scrolling only

---

## 📸 Screenshots

See the [screenshots section](#-ekran-görüntüleri) above — the same
images apply to both language sections.

---

## 🚀 Installation

### Option A — Prebuilt Windows `.exe` (recommended, no setup required)

1. Download the latest `4R022_Saat.exe` from this repo's
   [Releases](../../releases) page.
2. Double-click it. Python is not required.

> The `.exe` is built automatically, on a genuine Windows environment,
> by this repository's GitHub Actions workflow — see
> [`.github/workflows/build-windows.yml`](.github/workflows/build-windows.yml).

### Option B — Run from Python source (Windows / Linux / macOS)

**Requirements:** Python 3.10 or newer.

```bash
# Clone the repository
git clone https://github.com/<your-username>/4r022-saat.git
cd 4r022-saat

# (Optional but recommended) Create a virtual environment
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux / macOS:
source .venv/bin/activate

# Install optional features (system tray + notifications + automatic
# daylight saving time detection) — requirements.txt lives at the repo root:
pip install -r requirements.txt

# The application source lives in Main/; it finds assets/ automatically
# one directory up (at the repo root)
cd Main
python 4R022_Saat.py
```

> `pystray`, `pillow`, `plyer`, and `tzdata` in `requirements.txt` are
> **optional**. Without them the app runs perfectly fine — only the
> "run in background" and "OS notifications" settings will appear
> automatically disabled.

---

## 📘 Usage Guide

### First Launch
A short branded splash screen appears on startup, followed by a
smooth fade-in of the main window. The default language is Turkish;
switch to English anytime via **Settings → Language**.

### Navigation
Use the sidebar icons to switch between pages: **Home, World Clock,
Calendar, Stopwatch, Timer, Alarm, Settings.**

### Adding a Favorite City
On the **World Clock** page, search for a city and click **"Add to
Favorites."** Favorite cities appear both on the Home page and (if
enabled) in the system tray tooltip (first 3).

### Adding a Calendar Event
1. On the **Calendar** page, use `‹ ›` to change months and `« »` to
   change years.
2. Click the day you want to add an event to.
3. Click **"+ Add Event,"** enter a title and time.
4. Leave **"Remind Me"** on to get both an in-app popup and (if
   enabled) an OS notification when the date/time arrives.

### Setting an Alarm
On the **Alarm** page, click **"+ Add Alarm"** to create a new alarm.
Set its time and pick the days you want it to repeat on (listed with
full day names). If no day is selected, the alarm fires once and
disables itself automatically.

### Running in the Background
Turn on **Settings → Run in Background**, and closing the window (X)
will no longer quit the app — it keeps running in the system tray.
**Left-click** the tray icon to reopen the window; **right-click** for
a menu with an **"Exit"** option to fully quit.

### Where Is Your Data Stored?
All your settings, alarms, and events are stored locally on your
computer (accessible with one click from the Settings page):

```
Windows:   C:\Users\<YourUsername>\.4r022_saat\
Linux/Mac: ~/.4r022_saat/
    ├── json/config.json   → settings, favorites, alarms, events
    └── logs/uygulama.log  → application log
```

---

## 🛠️ Building the Windows `.exe`

There are three ways to build it yourself:

### 1) Automatic — GitHub Actions (recommended)
Fork this repo and push to `main`, or create a tag starting with `v`
(e.g. `v2.7.0V`), and GitHub will automatically build the `.exe` on its
own Windows runner, making it available under **Actions → Artifacts**
(and under **Releases** for tagged versions). No local Windows
machine required.

### 2) Local — Windows `build.bat`
Just double-click (from inside the `Build` folder):
```
cd Build
build.bat
```
It installs the required packages automatically and produces
`Build\dist\4R022_Saat.exe`.

### 3) Local — Linux / macOS `build.sh`
```bash
cd Build
chmod +x build.sh
./build.sh
```

Both methods use the same [`Build/4R022_Saat.spec`](Build/4R022_Saat.spec)
file, which bundles the app source from `Main/`, the icon
(`assets/icon.ico`), and all resource files automatically.

---

## 📁 Project Structure

```
4r022-saat/
├── Main/                        # Application source
│   └── 4R022_Saat.py            # Main application (single file)
├── assets/                      # Resources (sibling of Main/ and Build/)
│   ├── icon.ico / icon.png      # Window/taskbar + tray icon (opaque)
│   ├── icon_transparent.png     # Sidebar icon (transparent, next to "4R022" text)
│   ├── icon_full.png            # Full brand lockup (splash screen)
│   └── screenshots/             # README screenshots
├── Build/                       # Build (PyInstaller) tooling and output
│   ├── 4R022_Saat.spec          # PyInstaller build definition
│   ├── build.bat / build.sh     # Local build scripts
│   └── dist/ , work/            # Build output (not committed to git)
├── .github/workflows/
│   ├── build-windows.yml        # Automatic Windows .exe build (CI)
│   └── lint-and-smoke.yml       # Syntax check + Linux build + run test (CI)
├── requirements.txt              # Optional dependencies
├── LICENSE                       # Proprietary license (TR/EN)
├── CHANGELOG.md                  # Version history (v1.0 → v2.7.0V)
├── .gitignore
└── README.md                     # This file
```

---

## ❓ FAQ

**Does the app require an internet connection?**
No. All time calculations are done locally; no server connection is
made.

**Does the World Clock account for Daylight Saving Time (DST)?**
Yes. When the `tzdata` package is available (already bundled in the
prebuilt `.exe`), each country's UTC offset is computed from real
timezone rules and updates itself automatically across DST
transitions. Without `tzdata` (source-only runs on some Windows
Python installs), it falls back to fixed UTC offsets.

**Why does "Run in Background" appear greyed out?**
This feature requires the `pystray` and `pillow` libraries. If
running from source, run `pip install -r requirements.txt` from the
repo root. The prebuilt `.exe` already includes these libraries.

**Notifications show "Python" instead of the app name.**
This can happen on some systems only when running unpackaged via
`python 4R022_Saat.py` (from the `Main` folder) — the notification's
title text will still always start with "4R022 SAAT" regardless.
Using the prebuilt `.exe` avoids this cosmetic issue entirely.

---

## 🙏 Thank You

4R022 SAAT is our brand's **second project**. We sincerely thank you
for your strong interest and for choosing 4R022. Every piece of
feedback matters to us, and we will keep improving this app for you.
You can also find this note inside the app under
**Settings → About Us**.

---

## 📄 License

This project is protected by a **proprietary license**. The
software's source code or compiled form **may not be reverse
engineered, copied, modified, or redistributed/shared elsewhere
without authorization.** See the [LICENSE](LICENSE) file for details.

**Brand:** 4R022
**Founder:** Kaan Kross
**Copyright:** © 2026 Kaan Kross / 4R022 — All rights reserved.

<div align="center">
<sub>Manage your time professionally with 4R022 SAAT. ⏱️</sub>
</div>
