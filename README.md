# Meta-Skill Üretici

Kullanıcının belirttiği alana ve göreve özgü OpenCode skilllerini çok adımlı bir süreçte tanımlayan, planlayan ve Markdown (MD) formatında üreten bir OpenCode skillidir.

## Amacı

Meta-Skill Üretici, tek bir promptla skill üretmez. Kullanıcıyla 8–10 soru ile kapsamı netleştirir, bir plan taslağı oluşturur, planı onaylar, araç izinleri ve güvenlik kısıtlamalarını belirler, ardından skill'in MD taslağını yazar ve son onayla dosyaya döker. Bu sayede her skill, kullanıcının ihtiyacına özel ve onaylı bir şekilde üretilir.

## Çözdüğü Problem

OpenCode'da yeni bir skill oluşturmak için genellikle el ile SKILL.md yazmak gerekir. Meta-Skill Üretici, bu süreci rehberlik eden, onay noktaları içeren ve güvenlik-kısıtlama odaklı bir metodoloji sağlayarak skill üretimini standartlaştırır.

## Temel Özellikleri

- **Çok adımlı inşakoloji:** Soru-cevap, planlama, onay, taslak yazma ve son yazım onayı adımları.
- **Kullanıcı onayı:** Her kritik aşamada ayrı ayrı onay istenir; onay verilmediğinde işlem durur.
- **Markdown (MD) çıktı:** Üretilen skilller OpenCode SKILL.md standartında MD formatında sunulur.
- **Araç erişim izni:** Hangi araçlara erişim verileceği kullanıcıya sorulur ve nedeni açıklanır.
- **Güvenlik/sandbox kısıtlamaları:** Dosya sistemi ve ağ erişimi gibi güvenlik konuları kullanıcıyla tartışılır ve onay alınır.
- **Hata yönetimi:** Geri alınabilir ve geri alınamaz hatalar ayrı ayrı tanımlanır; geri alınamaz hatalarda kalıcı değişiklik yapılmadan önce onay istenir.
- **Sürümleme:** Her skill'e sürüm numarası atanır; güncelleme ve geri alma desteklenir.
- **Mevcut skill üzerine inşa:** Yeni skill, mevcut bir OpenCode skill veya araca dayanabilir; bu durum kullanıcıya bildirilir ve onay istenir.

## Kullanım Alanları

- Belirli bir alana özel (yazılım, veri, içerik, sistem vb.) OpenCode skillleri geliştirmek.
- Skill üretim sürecini standartlaştırmak ve onay noktaları eklemek.
- Güvenlik kısıtlamalı skilller üretmek.
- Mevcut OpenCode araçları üzerine yeni skilller inşa etmek.

## Skill'in Çalışma Mantığı

1. **Kapsamı netleştirme:** Kullanıcıdan hedef alan ve görev alınır; 8–10 soru ile skill çerçeşesi belirlenir.
2. **Plan taslağı:** Toplanan bilgilerle skill'in iş akışı, girdi/çıktı şeması ve araç ihtiyaçları planlanır.
3. **Plan onayı:** Plan kullanıcıya sunulur; onay, revizyon veya iptal seçenekleri sunulur.
4. **Araç izinleri:** Kullanılması planlanan araçlar, nedenleri ve güvenlik etkileriyle birlikte kullanıcıya sunulur; her araç için ayrı onay alınır.
5. **Güvenlik kısıtlamaları:** Dosya sistemi ve ağ erişimi gibi güvenlik konuları bildirilir; kullanıcı cevabına göre sandbox seviyesi ayarlanır.
6. **Taslak yazma:** Onaylanan plan ve kısıtlamalar ışığında skill'in MD taslağı yazılır.
7. **Taslak onayı:** Taslak gözden geçirilir; değişiklik istenirse güncellenir.
8. **Yazım onayı ve dosya oluşturma:** Final onay alındıktan sonra skill dosyası yazılır.

## Temel İş Akışı

```
Kullanıcı İstek → 8–10 Soru → Plan Taslağı → Plan Onayı → Araç İzinleri → Güvenlik Kısıtlamaları → MD Taslak → Taslak Onayı → Yazım Onayı → Skill Dosyası
```

## Gereksinimler

- OpenCode yüklü bir ortam.
- Skill'in çalıştırılacağı bir OpenCode yapılandırması (`.config/opencode` veya proje bazlı `.opencode`).

## Kurulum Talimatları

### Global Kurulum (Tüm OpenCode Oturumları İçin)

Skill'i global olarak kullanabilmek için şu klasöre kopyalayın:

```bash
cp -r meta-skill-generator ~/.config/opencode/skills/meta-skill-generator
```

Skill ID'si `meta-skill-generator` olacaktır. OpenCode otomatik olarak bu konumdaki skillleri keşfeder.

### Proje Bazlı Kurulum (Sadece Belirli Bir Proje İçin)

Projenizin kök dizininde şu yapıyı oluşturun:

```bash
mkdir -p .opencode/skills/meta-skill-generator
cp -r meta-skill-generator/* .opencode/skills/meta-skill-generator/
```

Bu şekilde skill yalnızca ilgili proje için kullanılabilir olacaktır.

## Kullanım Talimatları

Skill'i OpenCode'da çağırmak için:

```
@meta-skill-generator
```

veya skill tool ile:

```json
{
  "id": "meta-skill-generator"
}
```

Skill yüklendikten sonra, kullanıcı istediği alanı ve görevi belirtir ve çok adımlı inşakoloji başlatılır.

## Örnek Kullanım

**Kullanıcı:** "Python kodunda hata bulma skilli istiyorum."

**Meta-Skill Üretici:**

1. 8–10 soru sorar (girdi: dosya yolu, çıktı: hata listesi vb.)
2. Plan taslağı oluşturur
3. Plan onay alınır
4. Araç izinleri istenir (dosya_okuma, grep)
5. Güvenlik kısıtlamaları bildirilir
6. MD skill taslağı yazılır
7. Taslak onaylanır
8. Yazım onayı alınır ve dosya oluşturulur

## Örnek Çıktı

Üretilen bir skill'in ana yapısı şu şekildedir:

```markdown
# [Skill Adı]

**Versiyon:** 1.0.0  
**Açıklama:** [Tek cümlelik özet]  
**Hedef Alan:** [alan]  
**Hedef Görev:** [görev]  

## Girdi Şeması
| Alan | Tür | Zorunlu | Açıklama |
|------|-----|---------|----------|

## Çıktı Şeması
| Alan | Tür | Zorunlu | Açıklama |
|------|-----|---------|----------|

## Kullanılacak Araçlar
- [Araç]: [neden]

## Güvenlik ve Sandbox Kısıtlamaları
- Dosya sistemi: [kısıtlama]
- Ağ: [kısıtlama]

## İş Akışı
1. [Adım]

## Hata Yönetimi
- Geri alınabilir hatalar: [tanım]
- Geri alınamaz hatalar: [tanım ve prosedür]
```

## Dosya ve Klasör Yapısı

```
meta-skill-generator/
├── SKILL.md              # Ana skill talimatları (YAML frontmatter ile)
├── README.md             # Bu dosya; proje tanıtımı ve kullanım kılavuzu
├── LICENSE               # MIT lisansı
├── CHANGELOG.md          # Sürüm değişiklik geçmişi
├── CONTRIBUTING.md       # Katkıda bulunma kılavuzu
├── .gitignore            # Git'e dahil edilmemesi gereken dosyalar
├── references/
│   └── metodoloji.md     # Çok adımlı inşaya dair ayrıntılı metodoloji
└── examples/
    └── ornek-kullanim.md # Kullanım senaryosu ve örnek çıktı
```

## Katkıda Bulunma

1. Bu depoyu fork edin.
2. Yeni bir dal oluşturun (`git checkout -b gel/ozellik`).
3. Değişikliklerinizi yapın ve commit atın.
4. Dalınızı gönderin (`git push origin gel/ozellik`).
5. Bir pull request açın.

Hata raporları ve özellik istekleri için GitHub Issues bölümünü kullanabilirsiniz.

## Lisans Bu Proje

Bu proje MIT lisansı altında lisanslanmıştır. Detaylar için `LICENSE` dosyasına bakın.