[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextArchive

[İş akışı ve kabul kontrolleri](docs/WORKFLOW.tr.md)

> Bu herkese açık belge deposu Framework tanımına dayanır. Geliştirme, sürüm ve işletim hazırlığı ayrı inceleme gerektirir. Asıl Framework malzemesi ve geçmişi korunur.
>
> [Kaynak tanım](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextArchive/README.tr.md) · [Planlama ve analiz](https://github.com/human-centered-computing/nextroadmap/tree/main/NextArchive)

> **README dil standardı:** İngilizce kaynak ve yedek dildir. Sekiz README sürümü yukarıdan seçilebilir. [HCC politikası](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design)

## Depo ve modül bağımlılıkları

- **Bağımsız ürün deposu:** [NextArchive](https://github.com/human-centered-computing/nextarchive)
- [Framework depo kataloğu](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.tr.md)

**İlgili modüller ve depolar (tasarım bağlantılarıdır; çalışan entegrasyon kanıtı değildir):**

- [NextDocs](https://github.com/human-centered-computing/nextdocs) · [Framework tanımı](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextDocs/README.tr.md)
- [NextStorage](https://github.com/human-centered-computing/nextstorage) · [Framework tanımı](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextStorage/README.tr.md)
- [NextSearch](https://github.com/human-centered-computing/nextsearch) · [Framework tanımı](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextSearch/README.tr.md)
- [NextAudit](https://github.com/human-centered-computing/nextaudit) · [Framework tanımı](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextAudit/README.tr.md)

## Amaç

NextArchive, NextLife platformunda kayıtların saklanması, arşivlenmesi, geri getirilmesi ve yaşam döngüsü yönetimi için planlanan uygulama çalışma alanıdır.

## Tasarım ve kabul ölçütleri (önerilen)

Kayıtları saklamadan önce saklama süreleri, erişim ve silme kuralları belirlenmeli; gereksiz kişisel veri saklanmadan kaynak bilgisi korunmalıdır.

## Mimari

Uygulamaya özgü ayarlar, arayüzler ve entegrasyonlar burada bulunur. Ortak açık kaynak Core bileşenlerini buraya kopyalamak yerine [merkezî Core kataloğundan](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.tr.md) sürümleri belirlenerek kullanırız.

## Mevcut çalışma

Kişisel NextLife deposunda [mevcut NextArchive uygulama klasörü](https://github.com/muratdelen/NextLife/tree/main/apps/NextArchive) bulunuyor. Bu bağlantı ileride inceleme ve uyarlama için referanstır; **kaynak kodlar ve yapılandırmalar bu depoya henüz aktarılmadı**. Taşımadan önce bağımlılıklar, lisanslar, gizlilik ve sır niteliğindeki veriler gözden geçirilmelidir.

**Durum:** Yalnızca başlangıç dokümantasyonu; uygulama kodunun aktarımı yapılmadı.
