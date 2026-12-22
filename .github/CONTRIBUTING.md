# Katkı Rehberi / Contributing

Katkı vermek istediğiniz için teşekkürler. Bu proje **özel mülkiyet lisanslıdır** (bkz. [LICENSE.md](../LICENSE.md)); büyük değişikliklerden önce lütfen bir **issue** açıp yaklaşımı konuşalım — emeğiniz boşa gitmesin.
*Thanks for helping. The project is proprietary-licensed (see LICENSE.md): please open an issue and discuss larger changes first.*

## Geliştirme ortamı
```bash
git clone <depo-adresi> && cd 4R022_Saat_v3.0.0V
python -m venv .venv && . .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r Build/requirements-build.txt          # PySide6, tzdata, PyInstaller, pytest
python Main/4R022_Saat.py                            # uygulamayı çalıştır
```
## Çalıştırma, test, derleme
| Ne | Komut |
|---|---|
| Hızlı testler (~20 sn) | `QT_QPA_PLATFORM=offscreen python -m pytest -m "not slow"` |
| Tüm testler | `python -m pytest` |
| Tam derleme + paket doğrulaması | `python Build/build.py` (Windows: `Build\build.bat` çift tıklama) |
| Kararlılık ölçümü | `python scripts/soak_test.py 120` |

## Proje yapısı (kısaca)
- `saat/core/` — arayüzden **bağımsız** mantık (alarm, zamanlayıcı, takvim, depolama, migration…). Qt içe aktarmaz.
- `saat/ui/` — PySide6 arayüzü; yalnızca `UiContext` üzerinden Core'a erişir.
- `saat/services/` — işletim sistemi entegrasyonları (ses, başlangıç kaydı, yedek, gün doğumu hesabı).
- `saat/data/` — şehir/ülke veritabanı, bayraklar, çeviriler. `Build/` — derleme sistemi (kaynak klasörüdür, çıktı yazılmaz).

## Kurallar
1. **Test yazın.** Core değişikliği testsiz kabul edilmez; arayüz değişikliği için `tests/test_ui.py` desenlerine bakın. PR'dan önce `python -m pytest -m "not slow"` geçmeli.
2. **Çeviriler:** `saat/data/i18n/*.json` dosyalarını elle düzenlemeyin; `scripts/build_i18n.py` içindeki tabloyu değiştirip betiği çalıştırın (5 dil eşleşmesi ve `{yer tutucu}` uyumu doğrulanır). Yeni metin = 5 dilin hepsi.
3. **Renk kodu yazmayın:** renkler yalnızca `saat/core/theme.py` jetonlarından gelir; sayfalarda sabit renk kullanmayın.
4. **Performans:** pasif/gizli sayfa hiçbir iş yapmamalı; UI thread'inde bloklayan iş yapmayın; arka plan işi `WorkerManager` ile başlatılır.
5. **Veri güvenliği:** kullanıcı verisini silen/değiştiren her işlem yedek veya onay içermeli; yeni dosya biçimi için `core/migration.py` etkilenir mi, kontrol edin.
6. İşlevsiz buton, sahte özellik, boş sayfa eklemeyin.
7. Sürüm numarası `saat/__init__.py` içindedir; değiştirirseniz README ve CHANGELOG da güncellenmelidir (test denetler).
8. Kullanıcıyı etkileyen her değişikliği [CHANGELOG.md](../CHANGELOG.md)'ye yazın.

## Pull request
Kısa ve odaklı olsun; neyin neden değiştiğini, nasıl test ettiğinizi yazın (şablon otomatik gelir). Güvenlik açıklarını **PR/issue ile bildirmeyin** → [SECURITY.md](SECURITY.md).
Davranış kuralları: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
