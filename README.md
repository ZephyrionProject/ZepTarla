# ZepTarla

![Minecraft](https://img.shields.io/badge/Minecraft-1.21%2B-2ea043?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Paper%20%2F%20Purpur-3b82f6?style=flat-square)
![Java](https://img.shields.io/badge/Java-21%2B-f59e0b?style=flat-square)
![Lisans](https://img.shields.io/badge/Lisans-T%C3%BCm%20Haklar%C4%B1%20Sakl%C4%B1d%C4%B1r-64748b?style=flat-square)

Sunucular için kapsamlı tarla hasat ve ilerleme eklentisi. Tanımlı tarla bölgeleri, kademeli çapa ve çiftçi yükseltmeleri, kombo sistemi, otomatik tarla yenileme ve oyuncu pazarıyla bütünleşik bir tarım deneyimi sunar.

> Bu depo yalnızca tanıtım ve bilgilendirme amaçlıdır. Eklentinin kaynak kodları ve derlenmiş `.jar` dosyası bu depoda yer almaz.

## Özellikler

- **Özel Tarla Bölgeleri ve Otomatik Yenileme:** Seçim asası (wand) ile tarla alanları oluşturma, bölge koruması ve belirli aralıklarla otomatik ekin yenileme.
- **Çapa ve Çiftçi Yükseltme Kademeleri:** `hoes.yml` ve `farmer.yml` üzerinden özelleştirilebilir çapa seviyeleri, transfer koruması ve çiftçi rütbeleri.
- **Hasat Kombo, Etkinlik ve HUD:** Seri hasat komboları, sunucu geneli tarla etkinlikleri ve anlık ilerleme göstergesi (HUD).
- **Dahili Tarla Marketi:** Hasat ürünlerinin doğrudan alınıp satılabileceği özel market ve listeleme sistemi.
- **PlaceholderAPI ve SQLite:** Skor tabloları için PlaceholderAPI desteği ve otomatik kayıtlı SQLite oyuncu veritabanı.

## Gereksinimler ve Uyumluluk

| Bileşen | Durum |
| :--- | :--- |
| Paper / Purpur 1.21+ | Zorunlu |
| Java 21+ | Zorunlu |
| PlaceholderAPI | Opsiyonel (placeholder desteği için) |

## Komutlar

| Komut | Kısaltmalar | Açıklama | Yetki |
| :--- | :--- | :--- | :--- |
| `/tarla` | `/zeptarla` | Tarla menüsünü ve bölge/yönetim alt komutlarını açar | `zeptarla.use` / `zeptarla.admin` |

## Yetkiler

| Yetki | Açıklama | Varsayılan |
| :--- | :--- | :--- |
| `zeptarla.use` | Tarla menülerini ve temel komutları kullanma | Herkes |
| `zeptarla.admin` | Tarla bölgesi oluşturma ve yönetici komutları | OP |

## Satın Alma ve Destek

- **Web Sitesi:** [zephyrionproject.com](https://zephyrionproject.com)
- **GitHub:** [github.com/ZephyrionProject](https://github.com/ZephyrionProject)

---

© Zephyrion Project. Tüm hakları saklıdır. İzinsiz kopyalanamaz, dağıtılamaz veya yeniden paylaşılamaz.
