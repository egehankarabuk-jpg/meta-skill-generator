# Çok Adımlı İnşa Metodolojisi

Bu dosya, Meta-Skill Üretici skillinin izlediği çok adımlı inşakoloji hakkında ayrıntılı açıklamalar barındırır.

## Adım 1: Kapsamı Netleştirme

Kullanıcıdan hedef alanı ve görevi aldıktan sonra 8–10 açık soru sorulur. Bu sorular skill'in girdi/çıktı şeması, çalışma ortamı, hata davranışı ve mevcut araçlara bağımlılığı gibi tüm boyutları kapsar. Kullanıcının cevapları skill için "nokta-atışı" (scope) oluşturur.

## Adım 2: Plan Taslağı Oluşturma

Toplanan bilgiler ışığında skill'in iş akışı, girdi/çıktı yapısı, gerekli araçlar ve güvenlik kısıtlamaları içeren bir plan taslağı üretilir.

## Adım 3: Plan Onayı ve Revizyon

Plan taslağı kullanıcıya sunulur. Kullanıcı planı olduğu gibi benimseyebilir, yorumlayabilir ve değişiklik talep edebilir. Geri bildirim alındıktan sonra plan güncellenir ve tekrar onay için sunulur.

## Adım 4: Araç Erişim İzinleri

Skill geliştirme sürecinde ve çalışırken kullanılması planlanan her bir araç, nedeni ve güvenlik etkisiyle birlikte kullanıcıya sunulur. Kullanıcı her bir araç için ayrı ayrı Evet / Hayır verir. Reddedilen araç skill tanımından çıkarılır.

## Adım 5: Güvenlik / Sandbox Kısıtlamaları

Dosya sistemi erişimi, ağ çağrıları ve kalıcı değişiklik gibi güvenlik konuları kullanıcıya bildirilir. Kullanıcı cevabı çerçevesinde sandbox seviyesi ve kısıtlamalar skill tanımına eklenir. Kullanıcı onayı alınmadan kısıtlamalar zorunlu kılınamaz.

## Adım 6: Skill Taslağını Markdown (MD) Olarak Yazma

Onaylanan plan, araç izinleri ve güvenlik kısıtlamaları ışığında skill belirli bir MD şablonuna göre yazılır. Şablon girdi/çıktı şeması, araç listesi, güvenlik kısıtlamaları, iş akışı ve hata yönetimi bölümlerini içerir.

## Adım 7: Taslak Gözden Geçirme

Oluşturulan MD taslak kullanıcıya gösterilir. Kullanıcı onaylayabilir veya değişiklik isteyebilir. Değişiklik istenirse taslak güncellenir ve tekrar gözden geçirilir.

## Adım 8: Yazım Onayı ve Dosya Oluşturma

Çok adımlı süreç tamamlanmış olsa bile, skill dosyasının fiziksel olarak yazılması için ayrı bir yazım onayı alınır. Bu onay yalnızca o skill projesi için geçerlidir. Onay verildiğinde skill dosyası MD olarak kaydedilir ve sürüm 1.0.0 atanır; onay verilmediğinde hiçbir dosya yazılmaz.

## Hata Yönetimi

Üretilen skilllerde hata durumu iki kategoride değerlendirilir:

- **Geri Alınabilir Hata:** Çıktı doğrudan kullanıcıya sunulur ve düzeltme önerisi eklenir.
- **Geri Alınamaz Hata:** Ajan önce testi yapar ve kontrol eder. Hata tespit edilirse hata konumu ve düzeltme açıklanır. Kalıcı değişiklik yapmadan önce kullanıcıdan onay istenir.

## Sürümleme, Güncelleme ve Geri Alım

Her skill'e sürüm numarası atanır (x.y.z). Güncelleme yapıldığında önceki sürüm yedklenir. Belirli bir sürüme geri alma işlemi desteklenir.

## Mevcut Skill / Araç Üzerine İnşa

Yeni skill'in mevcut bir OpenCode skill'ine veya araca dayanıp dayanmayacağı çok adımlı süreç öncesinde kullanıcıya bildirilir. Kullanıcı onay verirse skill üzerine inşa edilir; onay verilmezse sıfırdan geliştirilir.