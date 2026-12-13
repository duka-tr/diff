[English](README.md) · **Türkçe**

<p align="center">
  <img src="public/favicon.svg" alt="Diff logosu" width="96" height="96">
</p>

<h1 align="center">Diff</h1>

**Tamamen tarayıcınızda çalışan, gizliliğe saygılı metin, JSON ve XML karşılaştırma aracı. Hiçbir şey yüklenmez; çerez ve analiz yok.**

İki metni yapıştırın ya da iki dosyayı sürükleyin, neyin değiştiğini görün: yan yana ya da tek sütunda, kelime veya
karakter düzeyinde vurgularla. Karşılaştırma cihazınızda, bir Web Worker içinde çalışır; metniniz hiçbir zaman
yüklenmez, saklanmaz ya da kaydedilmez.

**Aç:** [duka.tr/diff](https://duka.tr/diff/) · **Gizlilik:** [politika](https://duka.tr/diff/privacy/)

---

## Özellikler

- **Yan yana ve tek sütun görünüm** — iki tarafta da satır numaralarıyla.
- **Satır içi vurgular** — değişen satırlarda değişen kelimeler ya da karakterler işaretlenir.
- **Yapısal JSON ve XML** — anahtar/öznitelik sırası ve girinti yok sayılır; yalnızca gerçek veri değişiklikleri
  görünür. Geçersiz girdi taraf, satır ve sütunla bildirilir.
- **Yok sayma kuralları** — baştaki/sondaki ya da tüm boşluklar, büyük/küçük harf, boş satırlar.
- **Türkçe harf kuralları** — büyük/küçük harf yok sayılırken isteğe bağlı `I↔ı`, `İ↔i` eşlemesi
  (`SATIR` = `satır`, `kır` ≠ `kir`).
- **Değişikliklere odaklanma** — değişmeyen satırları gizleyin; gizli bloğa tıklayınca açılır.
- **Klavye kısayolları** — karşılaştırmak için `Ctrl+Enter`, değişiklikler arasında `Alt+↓` / `Alt+↑`.
- **İngilizce ve Türkçe arayüz**, açık ve koyu tema.
- **Hızlı** — tipik 10.000 satırlık dosyalar onlarca milisaniyede karşılaştırılır.

## Gizlilik

Gizlilik yalnızca söz olarak verilmez, tarayıcı tarafından uygulanır:

- Tüm işlem tarayıcınızda, bir Web Worker içinde yapılır. Sunucu tarafı yoktur.
- Sayfanın İçerik Güvenliği Politikası `connect-src 'none'` içerir; sayfa yanlışlıkla bile ağ isteği **yapamaz**.
- `localStorage` içinde yalnızca tercihleriniz (dil, tema, seçenekler) tutulur. Karşılaştırdığınız metinler saklanmaz.
- Çerez, analiz, üçüncü taraf betik, yazı tipi ya da CDN yoktur.

Ayrıntılar: [gizlilik politikası](https://duka.tr/diff/privacy/).

## Nasıl çalışır

Metinler normalleştirilir (JSON/XML ve yok sayma kuralları), satırlar Myers algoritmasıyla karşılaştırılır, ardından
değişen satırlar kelime ya da karakter düzeyinde yeniden karşılaştırılır. Ayrıntılar, yerelde çalıştırma, testler
ve proje yapısı için [İngilizce README](README.md).

## Destek ve iletişim

- Sorun ve önerileri [Issues](https://github.com/duka-tr/diff/issues) bölümüne yazın.
- İletişim: [support@duka.tr](mailto:support@duka.tr) · Web sitesi: [duka.tr](https://duka.tr)
- Depoya yıldız vermek, başkalarının projeyi bulmasına yardımcı olur.

## Katkıda bulunma

Çeviriler dahil pull request'ler memnuniyetle karşılanır. Önce duka.tr
[katkı rehberini](https://github.com/duka-tr/.github/blob/main/CONTRIBUTING.md) okuyun; güvenlik sorunlarını
[güvenlik politikasında](https://github.com/duka-tr/.github/blob/main/SECURITY.md) anlatıldığı gibi gizli olarak
bildirin. Projeye özel kurallar [İngilizce README](README.md#contributing)'dedir.

## Lisans

Copyright 2026 duka.tr. Diff, [Apache Lisansı 2.0](LICENSE) ile lisanslanmıştır.
Diff adı ve logosu lisansın kapsamında değildir; bkz. [NOTICE](NOTICE).
