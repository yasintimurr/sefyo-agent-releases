# Sefyo İmza Ajanı — Sürümler

Bu depo **yalnız dağıtım içindir**: Sefyo İmza Ajanı'nın kurulum
dosyaları ve otomatik güncelleme akışı buradan yayınlanır. Kaynak kod
özel depoda durur.

Ajan, e-dönüşüm aktivasyonunda mali mührünüzü okuyup belgeyi imzalayan
küçük bir programdır; Sefyo panelinde "Uygulamalar → Aktivasyon"
adımında gerekir. PIN'iniz bilgisayarınızdan çıkmaz.

## İndirme

Son sürüm: **[Releases](../../releases/latest)**

| İşletim sistemi | Dosya |
|---|---|
| macOS (Intel ve Apple Silicon) | `Sefyo-Imza-Ajani-<sürüm>-x64.dmg` |
| Windows 64 bit | `Sefyo-Imza-Ajani-Kurulum-<sürüm>-x64.exe` |
| Windows 32 bit (ve Windows 7) | `Sefyo-Imza-Ajani-Kurulum-<sürüm>-ia32.exe` |

Windows 7, 8, 8.1, 10 ve 11 desteklenir. macOS 10.13 ve üzeri.

## Güncelleme

Ajan güncellemeyi **kendisi** indirir ve siz programı kapatıp
açtığınızda kurar. Çalışırken kurulum yapılmaz: imzalama sırasında
kapanan bir ajan, aktivasyonu yarıda bırakırdı.

`latest.yml` / `latest-mac.yml` dosyaları bu akışa aittir, elle
indirilmez.

## Depoda ne yok

Kaynak kod, imza anahtarları ve yapılandırma. Yayınlar özel depodaki
CI/CD tarafından buraya itilir.
