---
name: how-agentic-translate
description: How-Agentic kitabını Çince aslından (docs/zh) Türkçeye (docs/tr) yüksek kalitede, tutarlı ve denetlenebilir biçimde çevirmek ve kalite kontrolünden geçirmek için proje-içi, ajan-bağımsız iş akışı skilli.
---

# How-Agentic Türkçe Çeviri ve QA Skilli

Bu skill, `datawhalechina/how-agentic` kitabının Türkçe çevirisini herhangi bir ajan veya model oturumundan aynı kalite standardıyla yürütmek için kullanılır.

## Başlamadan Önce (Zorunlu)

Herhangi bir çeviri veya denetim adımı yapmadan önce mutlaka şu dosyaları oku:
1. `translation/PROGRESS.md`
2. `translation/WORKFLOW.md`
3. `translation/STYLE.md`
4. `translation/GLOSSARY.md`
5. `translation/QUERIES.md`

Branch'in `tr-work` olduğunu doğrula. `main` branch'inde çeviri çalışması yapma.

## Mod ve Rol Ayrımı (Zorunlu)

Bu skill iki farklı rolde çalışır; görev prompt'una göre hangi rolde olduğunu baştan belirle:

- **Orkestratör modu** (kullanıcıyla doğrudan çalışan ana oturum): Faz 1 → Faz 2 (Çevirmen İşçi'yi CLI üzerinden çağırır) → Faz 3 (mekanik + çapraz model QA) → Faz 4 (insan okuması + kapanış) akışının tamamını yönetir.
- **Çevirmen İşçi modu** (`opencode run ...` gibi CLI komutuyla alt görev olarak çağrıldığında): **Yalnızca Faz 2'yi yürütür.**
  - Sadece istenen hedef çeviri dosyasını yazar ve temel yapı kontrolünü yapar.
  - **Asla** Faz 3'ü (`agy` veya başka bir QA ajanı çağırmayı) başlatmaz — özyinelemeli ajan çağrısı yasaktır.
  - `PROGRESS.md`, `GLOSSARY.md`, `QUERIES.md`, `site.json` dosyalarına dokunmaz; bulgularını yanıtındaki kısa raporda orkestratöre iletir.
  - Faz 1 web terim araştırması orkestratör tarafından önden yapılır; işçi gereksiz web aramalarıyla zaman harcamaz.

## Faz 1 — Analiz ve Ön Tarama (Orkestratör)

Hedef bölümü (`docs/zh/...`) ve çapraz kontrol referansını (`docs/en/...`) baştan sona oku:
1. Bölüm yapısını çıkar: başlık sayısı/seviyeleri, kod blokları, örnek veri blokları, yürütme yörüngesi örnekleri, tablolar, görseller, kaynakça sayısı.
2. `GLOSSARY.md` içinde **olmayan** veya kulağa yabancı gelen teknik terimleri listele.
3. Alışılmadık/yeni terimler için **web araştırması** yap (Türkçe AI/yazılım literatüründe yerleşmiş karşılıkları kontrol et).
4. Kritik yeni terimleri veya açık soruları `translation/QUERIES.md` ve `translation/GLOSSARY.md` (Aday bölümü) içine yaz; çeviriye geçmeden kullanıcı onayı gerekiyorsa sor.

## Faz 2 — Tam Bölüm Çevirisi

- **Model kuralı:** Ana çeviri `openai/gpt-6.2-sol` ile yapılır (`openai/...` sağlayıcısı zorunlu, `opencode-go/...` yasak). Zor veya soyut kesitlerde `openai/gpt-6.2-astra` / `openai/gpt-6.3-astra` kullanılabilir.
- **Bütünlük kuralı:** Bölüm varsayılan olarak alt başlıklara bölünmeden **tek bütün bağlamda** çevrilir (yalnızca çıktı sınırı gibi gerçek bir teknik kısıt varsa bağlamı koruyarak devam edilir).
- **Sözleşme:**
  - `STYLE.md` kurallarını eksiksiz uygula (`docs/zh` ana kaynak, `docs/en` çapraz kontrol; anlatıda "biz", okura "siz", doğal akademik kip "yapalım"; abartı/ekleme yok).
  - `GLOSSARY.md` Kilitli Terimler tablosuna uy; bağlam notlarını (örn. `strateji` vs. Ch.8 `politika`) ihlal etme.
  - Çalıştırılabilir kod bloklarındaki kod satırlarına, string literallerine ve kaynakça künyelerine **dokunma**; yalnızca Markdown kod bloğu içindeki `#` yorum satırlarını Türkçeleştir (`docs/en` standardı). `code/` dizinindeki gerçek dosyalara **asla dokunma**.
  - Örnek veri bloklarını (`A.md`, `B.md`) ve yürütme yörüngesi parametrelerini (`query="..."`) Türkçeleştir; yer/müze adlarını orijinal bırak.
  - Görsel yollarını `zh/` olarak koru; tüm `![alt metin]` ve şekil altyazılarını Türkçeleştir.
  - Emin olunmayan cümleleri veya sözlük dışı yeni terimleri gizleme — `translation/QUERIES.md`'ye raporla.

## Faz 3 — Mekanik Doğrulama ve Düşmanca QA (C1–C7 + Anti-Fabrication)

Çeviriyi yapan modelden **farklı bir model ailesiyle** (tercihen Gemini 4 Neon) kaynak (`zh`) + referans (`en`) + hedef (`tr`) üzerinden düşmanca inceleme yap.

### Mekanik Kontroller
- Başlık sayısı ve seviyeleri kaynakla eşleşiyor mu?
- Bölüm dosyası ise ilk satır `# <title>`, `site.json`'daki başlıkla birebir aynı mı?
- Kod blokları kaynakla bayt bayt aynı mı?
- Satır içi HTML etiket sayıları (`<strong>`, `<em>`, `<sup>`, `<sub>`), tablo sütunları ve kaynakça sayısı eşleşiyor mu?
- Görsel yolları sağlam mı? Kod blokları dışında sıfır Çince karakter kalmış mı?

### Düşmanca Kalite Kontrol Listesi (C1–C7)
Her bulguyu **`must-fix`** (doğruluk/yapı hatası) veya **`polish`** (üslup/akıcılık iyileştirmesi) olarak sınıflandır:

- **C1 — Kaynak dil sızıntısı ve eksiklik:** Kod blokları dışında kalmış Çince karakter, unutulmuş görsel `alt` metni, atlanmış paragraf veya cümle var mı? (İleri geçiş: `tr → zh`, geri geçiş: `zh → tr`.)
- **C2 — Terim tutarlılığı:** `GLOSSARY.md` Kilitli Terimler'e tam uyum var mı? Aynı terim bölüm içinde farklı şekillerde çevrilmiş mi? Bağlam dışı terim zorlaması var mı?
- **C3 — Değişmemesi gereken öğeler (Identity Tokens):** Sayılar, tarihler, model/ürün adları, dosya yolları, fonksiyon/araç adları, kaynakça künyeleri ve kod blokları bozulmadan korunmuş mu?
- **C4 — Anti-Fabrication (Uydurma/Ekleme Kontrolü):** Kaynakta olmayan açıklayıcı cümle, yorum, özetleme, sayı şişirme veya gereksiz bağlaç eklenmiş mi?
- **C5 — Biçimlendirme ve Markup:** Markdown linkleri (göreli yollar, yanlışlıkla eklenmiş `http://` yok), kalın/italik tutarlılığı (tanım parantezlerinde gereksiz italik yok), HTML etiketleri ve listeler sağlam mı?
- **C6 — Üslup, Hitap, Kip ve Çince Kalıp İzleri:** "Biz"/"siz" tutarlı mı? Doğal Türkçe akışı var mı? Çince kalıp izleri (`malzeme`, `on küsur`, kip kayması `belirlemeye devam eder`, ağır isimleştirmeler) temizlenmiş mi?
- **C7 — Paralel/Tekrarlı İfade Tutarlılığı:** Başlıklar, alt başlıklar, tablo etiketleri, şekil numaraları ve tekrar eden kavram adları bölüm genelinde tutarlı mı?

`must-fix` bulgularını düzelt; yargı gerektiren veya terim kararı içeren maddeleri `translation/QUERIES.md`'ye ekle.

## Faz 4 — İnsan Okuması ve Kapanış

1. Kullanıcıya bölüm özetini, mekanik kontrol sonucunu, QA bulgularını ve varsa `QUERIES.md` maddelerini sun.
2. Kullanıcı telefondan/rahat okumak isterse tek yönlü okuma çıktısı (Google Doc veya yerel site önizlemesi) hazırla; **Markdown her zaman tek kaynak kalır**.
3. Kullanıcı notlarını doğrudan Markdown'a işle; son bir kontrol turu yap.
4. `site.json` güncellendiyse `python3 tools/check_site.py` ve `python3 tools/check_release.py` çalıştır.
5. Yeni kesinleşen terimleri `translation/GLOSSARY.md` Kilitli bölümüne taşı; önceki bölümleri etkileyen değişiklik varsa `translation/PROGRESS.md` geri dönüş notlarına ekle.
6. `translation/PROGRESS.md`'yi güncelle ve `tr-work` branch'ine temiz bir commit at.
