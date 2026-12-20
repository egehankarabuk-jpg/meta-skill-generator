# Örnek Kullanım Senaryosu

Bu dosya, Meta-Skill Üretici skillinin doğru kullanımını ve beklenen çıktısını gösteren bir senaryoyu içerir.

## Senaryo: Python Kodunda Hata Bulma Skill'i Oluşturma

### Kullanıcı İsteği

"Python kodunda hata bulma skilli istiyorum."

### Meta-Skill Üretici Tepkisi

1. **8–10 Soru:** Kullanıcıdan hedef alan (yazılım), görev (Python kodunda hata bulma), girdi (dosya yolu veya kod bloğu), çıktı (hata listesi), zorunlu alanlar, dış kaynaklar, çıktı detayı, hata davranışı, kullanım sıklığı ve mevcut araçlara bağımlılık hakkında sorular sorulur.

2. **Plan Taslağı:** Toplanan bilgiler doğrultusunda skill'in iş akışı, girdi/çıktı şeması, gerekli araçlar (dosya_okuma, grep) ve güvenlik kısıtlamaları planlanır.

3. **Plan Onayı:** Plan kullanıcıya sunulur ve onaylanır.

4. **Araç İzinleri:** `dosya_okuma` ve `grep` araçları istenir; nedenleri ve güvenlik etkileri açıklanır; kullanıcı her iki araca da onay verir.

5. **Güvenlik Kısıtlamaları:** Dosya sistemi erişimi (okuma-yalnızca hedef dosya) ve ağ çağrısı (yok) bildirilir; kullanıcı onay verir.

6. **MD Taslak Yazma:** Skill'in MD taslağı şu şekilde oluşturulur:

```markdown
# Python Hata Bulucu

**Versiyon:** 1.0.0  
**Açıklama:** Belirtilen Python dosyasındaki sözdizimsel ve mantıksal hataları bulur ve düzeltme önerir.  
**Hedef Alan:** Yazılım  
**Hedef Görev:** Python kodunda hata bulma  

## Girdi Şeması
| Alan | Tür | Zorunlu | Açıklama |
|------|-----|---------|----------|
| dosya_yolu | string | Evet | Hata taraması yapılacak Python dosyasının yolu |

## Çıktı Şeması
| Alan | Tür | Zorunlu | Açıklama |
|------|-----|---------|----------|
| hatalar | array | Evet | Bulunan hata listesi |
| oneri | string | Hayır | Düzeltme önerisi |

## Kullanılacak Araçlar
- dosya_okuma: Dosya içeriğini okumak için
- grep: Hata kalıplarını aramak için

## Güvenlik ve Sandbox Kısıtlamaları
- Dosya sistemi: Okuma-yalnızca, hedef dosya
- Ağ: Yok
- Kalıcı değişiklik: Hayır

## İş Akışı
1. Dosyayı oku
2. Hata kalıplarını ara
3. Sonuçları derle
4. Düzeltme öner

## Hata Yönetimi
- Geri alınabilir hatalar: Çıktı doğrudan kullanıcıya sunulur.
- Geri alınamaz hatalar: Test edilip kontrol edilir; kalıcı değişiklik yapılmadan önce onay istenir.

## Sürüm Geçmişi
- v1.0.0: İlk sürüm
```

7. **Taslak Onayı:** Taslak gözden geçirilir ve onaylanır.

8. **Yazım Onayı ve Dosya Oluşturma:** Final onay alındıktan sonra skill dosyası `python-hata-bulucu` ID'siyle MD formatında kaydedilir.

### Beklenen Sonuç

Kullanıcıya hazır, sürümlenebilir (v1.0.0) ve güvenli bir OpenCode skilli teslim edilir. Skill, `dosya_okuma` ve `grep` araçlarına erişim izniyle, yalnızca hedef dosyayı okuma yetkisine sahiptir.