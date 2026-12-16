# Stil, Ton ve Çeviri Kuralları (STYLE.md)

Bu belge tüm bölümler için bağlayıcıdır. Kural değişikliği yalnızca kullanıcı onayıyla yapılır.

## 1. Kaynak Stratejisi

- **Ana kaynak:** `docs/zh/` (Çince orijinal). Anlam, yapı ve vurgu buradan alınır.
- **Referans:** `docs/en/` (İngilizce sürüm). Muğlak cümlelerde çapraz kontrol, özel ad/terim hizalaması ve kullanıcı teyidi için kullanılır; tek başına kaynak olarak çevrilmez.

## 2. Ton, Hitap ve Kip

- **Genel ton:** Sakin, somut, bildirimsel teknik kitap Türkçesi. Pazarlama/hype sıfatları ("devrim niteliğinde", "olağanüstü", "çığır açan") eklenmez.
- **Hitap:**
  - Anlatı / rehberlikte **"biz"** ("Bu bölümde ... inceleyeceğiz").
  - Okura doğrudan seslenirken **"siz"** ("sen" kullanılmaz).
- **Kip:** Türkçenin doğal ders ve akademik kitap diline uygun, akıcı ve tutarlı kip tercih edilir (örn. kapsayıcı "yapalım", "inceleyelim", "yürüyelim"). Bağlam gerçekten sert bir sistem/protokol kısıtı gerektirmiyorsa yapay emir kipine zorlanmaz.
- **Cümle ritmi:** Kısa ve orta uzunlukta, net cümleler. Çince'nin uzun, virgülle zincirlenen cümleleri ve yoğun isim tamlamaları (`的` yığınları) Türkçede doğal fiil cümlelerine açılır.
- **Karşıtlıklar:** `而不仅仅在于`, `不仅仅` gibi sıkışık karşıtlıklar gerekiyorsa iki cümleye bölünür; okunabilirlik korunur.
- **Sıfır ekleme (Anti-Fabrication):** Kaynakta olmayan açıklayıcı cümle, yorum, "yani ..." eklemesi veya gereksiz bağlaç ("dolayısıyla", "bu nedenle", "ayrıca") uydurulmaz.

## 3. Kod, Örnek Veri, Trace ve Yer Adları

| İçerik Türü | Kural | Açıklama |
|---|---|---|
| Çalıştırılabilir kod blokları (`.py`, shell, JSON şema kodu vb.) | **Kod ve string'ler dokunulmaz; `#` yorumları Türkçe** | `docs/en/` standardıyla aynı: kod satırları, hata mesajları ve string literalleri `code/` ile birebir korunur; yalnızca Markdown kod bloğu içindeki `#` yorum satırları Türkçeleştirilir. `code/` dizinindeki gerçek dosyalara **asla dokunulmaz**. |
| Örnek belge / veri blokları (`A.md`, `B.md` gibi metin örnekleri) | **Türkçeye çevrilir** | Okuyucunun bölümü takip edebilmesi için anlamlı veri içerikleridir. |
| Yürütme yörüngesi örnekleri ve araç argümanları (`query="..."`) | **Türkçeye çevrilir** | Etiketler (`Kullanıcı görevi`, `Araç isteği`, `Araç sonucu`, `Yanıt özeti`), özetler ve `query="..."` gibi parametre değerleri konsept anlatımı olduğu için Türkçeleştirilir; dosya adları (`A.md`) ve fonksiyon/araç adları (`search_web`, `read_document`) korunur. Gözlemlenebilirlik bağlamında ayrı bir teknik terim olan `trace` için **iz** kullanılır. |
| Yer, şehir, müze, kişi adları (örn. Hangzhou, Zhejiang İl Müzesi) | **Orijinal kalır** | Kültürel yerelleştirme yapılmaz; kitap bağlamı korunur. |
| Kaynakça künyeleri (`[1] RUSSELL S, ...`) | **Dokunulmaz** | Akademik künye biçimi aynen korunur. |

## 4. Yapısal Sadakat ve Görseller

- **Yapı:** Başlık seviyeleri ve sırası, paragraf karşılığı, tablo sütunları ve bağlantılar korunur.
- **Başlık uyumu:** `site.json`'daki her bölüm başlığı, ilgili dosyanın ilk satırındaki `# ...` başlığıyla **birebir aynı** olmalıdır (`tools/check_site.py` bunu denetler).
- **Satır içi HTML/Markdown:** `<strong>`, `<em>`, `<sup>[n]</sup>`, `<sub>`, kod içi `` `...` `` ve matematiksel ifadeler korunur; biçim karmaşası yaratılmaz (kalın tanım içinde gereksiz italik açılmaz).
- **Yazarın küçük tutarsızlıkları:** Açık yazım hatası olmadıkça yazarın kendi ifade farkları "düzeltilmez" (örn. bir yerde "düşünme", başka soruda "karar verme" demişse kaynağa sadık kalınır).
- **Görseller (Faz 1):**
  - Görsel yolları `docs/en/` ile aynı şekilde `../../assets/chapterNN/zh/...` olarak korunur.
  - Tüm `![alt metin]` ve şekil altyazıları (`Şekil X-Y: ...`) eksiksiz ve anlaşılır biçimde Türkçeye çevrilir.
  - Görsel içi metinlerin Türkçeleştirilmesi (`docs/assets/chapterNN/tr/`) isteğe bağlı Faz 2'ye bırakılmıştır.

## 5. Kaçınılacak Tipik Çeviri İzleri (Çince → Türkçe)

- Çince `材料` → körüne **"malzeme"** çevirisi yerine bağlama göre **bilgi**, **belge**, **kaynak**, **veri**.
- Çince `十几行` → **"on küsur satır"** yerine doğal Türkçe (**yaklaşık on beş satır**, **on beş satır civarı**).
- Kip kayması: `依然规定了` → "belirlemeye **devam eder**" yerine "yine **belirler**".
- Ağır isimleştirme: "... karar vermeye katılmasıdır" yerine "... belirlenmesinde rol almasıdır".
- Bağlam dışı sözlük dayatması: genel bağlamda "seçim politikası" yerine **seçim stratejisi** (`politika` yalnızca Ch.8 RL bağlamında).
- `yürütme` yığılması: Çekirdek sabit terimler (`Araçlar ve Yürütme`, `yürütücü katman`, `yürütücü program`, `yürütme ortamı`, `yürütme yörüngesi`) dışında düz `运行` (*run*) ve `执行` (*execute*) fiil/tamlamalarında doğal Türkçe (`çalışma`, `çalıştırma`, `çalışma döngüsü`, `çalışma kaydı`, `aracı çalıştırmak`) kullanılır.
