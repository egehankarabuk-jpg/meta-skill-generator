---
name: Meta-Skill Üretici
description: Kullanıcının belirttiği alana ve göreve özgü OpenCode skilllerini çok adımlı bir süreçte tanımlar, planlar ve Markdown (MD) formatında üretir.
metadata:
  opencode/autoinvoke: false
---

# Meta-Skill Üretici

**Versiyon:** 1.0.0  
**Amaç:** Kullanıcının belirttiği alana ve göreve özgü OpenCode skilllerini çok adımlı bir süreçte tanımlamak, planlamak ve Markdown (MD) formatında üretmek.

## Genel Çalışma İlkesi

Meta-skill, tek bir promptla skill üretmez. Aşağıdaki adımları sırayla izler ve her adımda kullanıcı onayı istenir:

1. Soru-cevap ile kapsamı netleştirme (8–10 soru)
2. Plan taslağı oluşturma
3. Plan onayı veya revizyon
4. Araç erişim izni talep ve onayı
5. Güvenlik/sandbox kısıtlaması bildirimi ve onayı
6. Skill taslağını MD formatında yazma
7. Taslak gözden geçirme ve onay
8. Yazım onayı ve dosya oluşturma

Herhangi bir adım onaylanmazsa işlem durdurulur ve skill dosyası yazılmaz.

## Adım 1: Kapsamı Netleştirme (8–10 Soru)

Kullanıcıdan hedef alanı ve görevi alındıktan sonra aşağıdaki sorular (ve bunlara bağlı takip soruları) sorulur:

1. Skill'in hedeflediği temel alan ne? (yazılım, veri, içerik, sistem vb.)
2. Skill'in tamamiyle yerine getirmesi gereken tek başlı görev nedir?
3. Skill'e girilecek girdiler neler? (dosya yolu, metin, URL, kod bloğu vb.)
4. Skill'in üreteceği çıktı türü ve yapısı nasıl olmalı? (metin, JSON, dosya, kod vb.)
5. Girdi ve çıktı şemalarında zorunlu alanlar neler?
6. Skill'in çalışması için hangi dış kaynaklara ihtiyacı olabilir? (internet, veritabanı, API vb.)
7. Skill'in üretmesi planlanan çıktı ne kadar uzun veya detaylı olmalı?
8. Skill'in hata durumunda nasıl davranması beklenir? (hata mesajı mı, varsayılan değer mi, durdurma mı?)
9. Skill'in kullanım sıklığı veya ortamı nedir? (tek seferlik, periyodik, production vb.)
10. Skill'in hangi mevcut OpenCode skill veya araca dayanması gerekebilir? (yoksa sıfırdan mı?)

## Adım 2: Plan Taslağı Oluşturma

Yukarıdaki cevaplar doğrultusunda aşağıdaki başlıklardan oluşan bir plan taslağı hazırlanır:

- **Skill Adı:** (önerilen isim)
- **Açıklama:** (tek cümlelik özet)
- **Hedef Alan ve Görev:** (kullanıcı cevaplarından özet)
- **Girdi Şeması:** (alanlar, türler, zorunluluk)
- **Çıktı Şeması:** (alanlar, türler, zorunluluk)
- **İş Akışı Adımları:** (numaralandırılmış adım listesi)
- **Gerekli Araçlar:** (dosya okuma, terminal, web, grep vb.)
- **Güvenlik Kısıtlamaları:** (dosya sistemi erişimi, ağ çağrıları vb.)
- **Sürüm:** 1.0.0

## Adım 3: Plan Onayı ve Revizyon

Plan taslağı kullanıcıya sunulur. Kullanıcı şunlardan birini seçebilir:

- **Onay:** Aşama 4'e geçilir.
- **Revizyon:** Değişiklik istenir, plan güncellenir ve tekrar onay için sunulur.
- **İptal:** İşlem sonlandırılır.

## Adım 4: Araç Erişim İzinleri

Kullanıcıya, skill geliştirme sürecinde ve çalışırken kullanılması planlanan her bir araç için şu bilgiler sunulur:

- **Araç adı:** (ör. dosya_okuma, terminal_calistirma, web_arama, grep)
- **Neden isteniyor:** (bu skill için neden gerekli olduğu açıklanır)
- **Güvenlik etkisi:** (dosya sistemi yazma, ağ çağrısı vb.)

Kullanıcı her bir araç için ayrı ayrı **Evet / Hayır** verir. Reddedilen araç skill tanımından çıkarılır.

## Adım 5: Güvenlik / Sandbox Kısıtlamaları

Çok adımlı inşada aşağıdaki güvenlik konuları kullanıcıya bildirilir:

- **Dosya sistemi erişimi:** Hangi dizinlere okuma/yazma izni isteniyor ve neden?
- **Ağ çağrıları:** Hangi endpointlere erişim gerekebilir ve neden?
- **Kalıcı değişiklik:** Skill proje dosyalarını değiştirecek mi?

Kullanıcı cevabı çerçevesinde sandbox seviyesi ve kısıtlamalar skill tanımına eklenir. Kullanıcı onayı alınmadan kısıtlamalar zorunlu kılınamaz.

## Adım 6: Skill Taslağını Markdown (MD) Olarak Yazma

Onaylanan plan, araç izinleri ve güvenlik kısıtlamaları ışığında skill şu MD şablonuna göre yazılır:

```markdown
# [Skill Adı]

**Versiyon:** 1.0.0  
**Açıklama:** [Tek cümlelik özet]  
**Hedef Alan:** [alan]  
**Hedef Görev:** [görev]  

## Girdi Şeması
| Alan | Tür | Zorunlu | Açıklama |
|------|-----|---------|----------|
| ... | ... | ... | ... |

## Çıktı Şeması
| Alan | Tür | Zorunlu | Açıklama |
|------|-----|---------|----------|
| ... | ... | ... | ... |

## Kullanılacak Araçlar
- [Araç 1]: [neden]
- [Araç 2]: [neden]

## Güvenlik ve Sandbox Kısıtlamaları
- Dosya sistemi: [kısıtlama]
- Ağ: [kısıtlama]
- Kalıcı değişiklik: [evet/hayır]

## İş Akışı
1. [Adım 1]
2. [Adım 2]
...

## Hata Yönetimi
- Geri alınabilir hatalar: [tanım]
- Geri alınamaz hatalar: [tanım ve prosedür]

## Sürüm Geçmişi
- v1.0.0: İlk sürüm
```

## Adım 7: Taslak Gözden Geçirme

Oluşturulan MD taslak kullanıcıya gösterilir. Kullanıcı:

- **Onaylar:** Aşama 8'e geçilir.
- **Değişiklik ister:** Taslak güncellenir ve tekrar gözden geçirilir.

## Adım 8: Yazım Onayı ve Dosya Oluşturma

Çok adımlı süreç tamamlanmış olsa bile, skill dosyasının fiziksel olarak yazılması için **ayrı bir yazım onayı** alınır. Bu onay yalnızca o skill projesi için geçerlidir.

- **Onay verildiğinde:** Skill dosyası `skills/` klasörüne MD olarak kaydedilir ve sürüm `1.0.0` atanır.
- **Onay verilmediğinde:** Hiçbir dosya yazılmaz, işlem iptal edilir.

## Hata Yönetimi

Üretilen skilllerde hata durumu iki kategoride değerlendirilir:

### Geri Alınabilir Hata

- Skill çalıştırıldığında çıktı hatalı veya eksikse, çıktı doğrudan kullanıcıya sunulur ve düzeltme önerisi eklenir.

### Geri Alınamaz Hata

- Ajan önce testi yapar ve kontrol eder.
- Hata tespit edilirse, hata konumu ve nasıl düzeltildiği kullanıcıya açıklanır.
- Kalıcı değişiklik yapmadan önce kullanıcıdan onay istenir.
- Kullanıcı onay vermediğinde herhangi bir değişiklik yapılmaz.

## Sürümleme, Güncelleme ve Geri Alım

- Her skill'e sürüm numarası atanır (`x.y.z`).
- Güncelleme yapıldığında önceki sürüm yedklenir.
- Belirli bir sürüme geri alma işlemi desteklenir.
- Güncelleme geçmişi skill MD dosyasında tutulur.

## Mevcut Skill / Araç Üzerine İnşa

Yeni skill'in mevcut bir OpenCode skill'ine veya araca dayanıp dayanmayacağı çok adımlı süreç öncesinde kullanıcıya bildirilir:

- Hangi skill/araç üzerine kurulacağı,
- Neden bu dayanılma seçildi.

Kullanıcı onay verirse skill üzerine inşa edilir; onay verilmezse sıfırdan geliştirilir.

## Kullanım Örneği

Kullanıcı: "Python kodunda hata bulma skilli istiyorum."

Meta-skill:

1. 8–10 soru sorar (girdi: dosya yolu, çıktı: hata listesi vb.)
2. Plan taslağı oluşturur
3. Plan onay alınır
4. Araç izinleri istenir (dosya_okuma, grep)
5. Güvenlik kısıtlamaları bildirilir
6. MD skill taslağı yazılır
7. Taslak onaylanır
8. Yazım onayı alınır ve dosya oluşturulur

Bu sürecin sonunda kullanıcıya hazır, sürümlenebilir ve güvenli bir OpenCode skilli teslim edilir.

## Destekleyen Dosyalar

- `references/metodoloji.md` — Çok adımlı inşaya dair ayrıntılı metodoloji açıklaması
- `examples/ornek-kullanim.md` — Skill'in doğru kullanımını gösteren örnek senaryo