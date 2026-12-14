# Açık Terim ve Çeviri Soruları (QUERIES.md)

Çeviri ve inceleme sırasında net karar gerektiren terimler, belirsiz cümleler ve web araştırması bulguları burada toplanır. Kullanıcı karar verdikçe ilgili madde `GLOSSARY.md` veya `STYLE.md`'ye işlenip **Kapatıldı** olarak işaretlenir.

---

## Açık Sorular

### Q-001 — `harness` / `Agent Harness` (Bölüm 1–2 öncesi netleştirilecek)
- **Bağlam:** Kitap Ch.1'de `运行程序` ("yürütücü program") diyerek tanıttığı aktöre Ch.2'den itibaren `Agent Harness` / `Harness` adını veriyor (modeli çağıran, araçları çalıştıran, döngüyü ve izinleri yöneten çevreleyici yazılım katmanı).
- **Web araştırması bulgusu (Türkçe yazılım/AI kullanımı):**
  - Geleneksel yazılım testinde (`test harness`): **test altyapısı**, **test düzeneği**, **test çerçevesi** (ISTQB Türkçe sözlükte *test kuluçkası* geçse de pratikte kullanılmıyor).
  - Modern AI ajan literatüründe (`agent harness`): terim çok yeni olduğu için Türkçede en yaygın biçimler doğrudan **`harness` / `agent harness`** (kesme işaretiyle `harness'ı`) veya kavramsal çeviri olarak **ajan altyapısı**, **yürütücü katman**, **kontrol katmanı**.
- **Seçenekler:**
  1. **`harness` (İngilizce kalsın):** İlk geçişte `yürütücü katman (Agent Harness)` ya da `Agent Harness (yürütücü altyapı)` diye açıklayıp devamında `harness` kullanmak. *(Artısı: uluslararası literatür ve Claude Code / agentic ekosistemiyle birebir uyumlu; eksisi: Türkçe metinde ek alırken `harness'in` biraz yabancı durabilir.)*
  2. **Türkçe sabit terim (`yürütücü katman` veya `ajan altyapısı`):** İlk geçişte `(Agent Harness)` paranteziyle verip devamında Türkçe gitmek. *(Artısı: okuma akıcılığı yüksek; eksisi: `infrastructure` / `framework` ile karışma riski, `Agent Infra` (Ch.10) ile `altyapı` çakışır — bu yüzden Türkçe seçilecekse `altyapı` yerine **`yürütücü katman`** veya **`yürütücü program`** daha ayırt edici olur.)*
  3. **Karma:** Ch.1'de `yürütücü program`, Ch.2'de `Agent Harness` kavramı resmen tanıtılınca `harness` olarak devam etmek.
- **Durum:** Açık — kullanıcı kararı bekleniyor.

### Q-002 — `运行轨迹` / `execution trajectory` (Bölüm 1 öncesi netleştirilecek)
- **Bağlam:** Ajanın bir görev boyunca yaptığı model çağrıları, araç istekleri, araç sonuçları ve nihai yanıtın oluşturduğu ardışık kayıt/iz. (Ch.8 RL bölümünde de `trajectory` kavramıyla bağlanıyor.)
- **Seçenekler:**
  1. **yürütme yörüngesi** (ilk geçişte `yürütme yörüngesi (Execution Trajectory)`) — Ch.8 RL'deki `yörünge` (`trajectory`) ile birebir tutarlı; ilk duyuşta biraz akademik/fizik tınısı var.
  2. **yürütme izi** / **çalışma izi** — Ch.1–7'de çok doğal ve anlaşılır, ama Ch.8 RL'de `trajectory` (`yörünge`) ile köprü kurarken ayrım notu gerekir (`trace` = iz, `trajectory` = yörünge).
  3. **yürütme akışı** — doğal ama `iş akışı` (`workflow`) ile karışabilir.
- **Not:** Ch.1 ön taramasında Türkçe RL/ajan kaynaklarında yerleşmiş karşılık tekrar web'den teyit edilecek.
- **Durum:** Açık — kullanıcı kararı bekleniyor.

---

## Kapatılan Sorular

*(Karar verilen maddeler tarih ve sonuçla buraya taşınır.)*
