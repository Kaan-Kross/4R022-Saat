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
