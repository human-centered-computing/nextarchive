# NextArchive · Saklama ve yetkili erişim

[English](WORKFLOW.md) · [Türkçe](WORKFLOW.tr.md) · [Modül sayfası](../README.tr.md)

Önerilen iş akışı. Bu depo belge aşamasındadır; çalışan hizmeti, otomasyonu veya üretim dağıtımını doğrulamaz.

Yetkili kaydı, gerekli en az veriyle, izlenebilir kaynak ve saklama kuralıyla koru. Erişim kapsamla sınırlıdır; imha otomatik değildir.

![Saklama ve yetkili erişim](../assets/workflow.tr.svg)

## Adımlar

1. Kaydı, sorumlu rolü, geçerli sürümü, kaynağı ve hedef kitleyi belirle. Kısıtlı ham veriyi açık kayıtlara kopyalama.
2. Geçerli saklama süresini ve bilinen saklama yükümlülüklerini belirle. Kurallar çelişiyorsa bildir; sürenin dolmasından silme yetkisi çıkarma.
3. Yetkili sürümü ve gerekli en az üst veriyi sakla. Kaynağa ve saklama kuralına bağlantı ver.
4. Erişim talebinde isteyenin yetkisini ve izin verilen amacı doğrula. Kısıtlı içeriği çoğaltmadan erişim olayını kaydet.
5. İnceleme zamanı kuralı ve mevcut saklama yükümlülüklerini kaydet. İmha önerisini yetkili insana yönlendir; ancak ilgili usul ve insan kararı varsa uygula.

## Durma koşulu

Bekletme kararı çözülmediyse, saklama kuralı belirsizse veya insan yetkilendirmesi yoksa kaydı imha etme.

## Önerilen kabul kontrolleri

- Saklama yükümlülüğü veya belirsiz kural otomatik imhayı engeller.
- Yetkisiz istek sahibi kaydı veya gereksiz özel üst veriyi alamaz.
- Yetkili inceleyen, saklanan sürümün, kuralın ve kayıtlı sonucun izini sürebilir.

İncelenen kaynak: [`main` README](https://github.com/human-centered-computing/nextarchive/blob/daf80d5a355393f95eb396e80e60ea1a2134ccc4/README.md) · [NextHumanAI](https://github.com/human-centered-computing/nexthumanai/tree/main/Modules/NextArchive).
