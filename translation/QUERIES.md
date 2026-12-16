# Açık Terim ve Çeviri Soruları (QUERIES.md)

Çeviri ve inceleme sırasında net karar gerektiren terimler, belirsiz cümleler ve web araştırması bulguları burada toplanır. Kullanıcı karar verdikçe ilgili madde `GLOSSARY.md` veya `STYLE.md`'ye işlenip **Kapatıldı** olarak işaretlenir.

---

## Açık Sorular

### Q-005 — `取舍` / `trade-off` (düşük öncelikli not)
- **Bağlam:** `README_TR.md`'de **ödünleşim**, Bölüm 1.4.2 başlığında (`Otonominin Kapsamı ve Getirdiği Ödünler`) **ödün** kullanıldı.
- **Durum (16 Aralık 2026):** Kullanıcı Bölüm 1'de **ödün** olarak kalmasını tercih etti; gerekirse ekip/editör gözden geçirmesinde tüm kitap genelinde tekrar değerlendirilebilir.

---

## Kapatılan Sorular

### Q-001 — `harness` / `Agent Harness`
- **Bağlam:** Kitap 1. bölümün başında `运行程序` (**yürütücü program**) diyor. [Aynı bölümde](../docs/zh/part01/chapter01.md#151-循环与运行系统) programı ve destek bileşenlerini birlikte `智能体运行系统（Agent Harness）` olarak tanımlıyor; ardından `Harness` kısaltmasını kullanıyor.
- **Web araştırması bulgusu (Türkçe yazılım/AI kullanımı):**
  - Geleneksel yazılım testinde (`test harness`): **test altyapısı**, **test düzeneği**, **test çerçevesi** (ISTQB Türkçe sözlükte *test kuluçkası* geçse de pratikte kullanılmıyor).
  - Türkçe örneklerde [İngilizce `Agent Harness` kullanımı](https://tr.linkedin.com/pulse/agent-harness-g%C3%BCne%C5%9F-alcan-nwutf) ve [koşum katmanı](https://tr.linkedin.com/pulse/ajan-tabanl%C4%B1-yapay-zeka-ko%C5%9Fum-katmanlar%C4%B1-yasin-kalli-scsr-9ehdf) görülüyor. Bu örnekler yerleşik tek bir karşılık göstermiyor.
  - Kitabın 10. bölümde de atıf verdiği [LangChain tanımı](https://www.langchain.com/blog/the-anatomy-of-an-agent-harness), `harness` kapsamına model dışındaki kodu, yapılandırmayı ve yürütme mantığını alıyor. Kitabın [10. bölümü](../docs/zh/part02/chapter10.md) ayrımı somutlaştırıyor: `Agent Harness` model–araç döngüsünü yönetiyor; `Agent Infra` yürütme ortamını, kalıcı depolamayı ve zamanlama kaynaklarını sağlıyor.
- **Seçenekler:**
  1. **`harness` (İngilizce kalsın):** İlk geçişte `yürütücü katman (Agent Harness)` ya da `Agent Harness (yürütücü altyapı)` diye açıklayıp devamında `harness` kullanmak. *(Artısı: uluslararası literatür ve Claude Code / agentic ekosistemiyle birebir uyumlu; eksisi: Türkçe metinde ek alırken `harness'in` biraz yabancı durabilir.)*
  2. **Türkçe sabit terim (`yürütücü katman` veya `ajan altyapısı`):** İlk geçişte `(Agent Harness)` paranteziyle verip devamında Türkçe gitmek. *(Artısı: okuma akıcılığı yüksek; eksisi: `infrastructure` / `framework` ile karışma riski, `Agent Infra` (Ch.10) ile `altyapı` çakışır — bu yüzden Türkçe seçilecekse `altyapı` yerine **`yürütücü katman`** veya **`yürütücü program`** daha ayırt edici olur.)*
  3. **Karma:** Ch.1'in başında `yürütücü program`, aynı bölümde `Agent Harness` kavramı tanıtılınca `harness` olarak devam etmek.
  4. **Ajan yürütme sistemi:** Çince adlandırmadaki `运行系统` bileşenini doğrudan karşılar; `yürütücü katman`a göre daha uzun, sistemin tamamıyla karışmaya daha açık.
- **Karar (15 Aralık 2026, kullanıcı onayı):** İlk geçişte **yürütücü katman (Agent Harness)**, sonraki geçişlerde **yürütücü katman**. Böylece `Agent Infra` için `altyapı` ayrımı korunur. Kaynak açıkça `运行程序` dediğinde kilitli **yürütücü program** karşılığı geçerliliğini korur.

### Q-002 — `运行轨迹` / `execution trajectory`
- **Bağlam:** Ajanın bir görev boyunca yaptığı model çağrıları, araç istekleri, araç sonuçları ve nihai yanıtın oluşturduğu ardışık kayıt. 1. bölümün Çince metni `运行轨迹` derken [İngilizce referans](../docs/en/part01/chapter01.md#134-execution-trace-analysis) `execution trace` diyor. 8. bölümde Çince `轨迹`, İngilizce `trajectory` olarak karşılanmış.
- **Seçenekler:**
  1. **yürütme yörüngesi** (ilk geçişte `yürütme yörüngesi (Execution Trajectory)`) — Ch.8 RL'deki `yörünge` (`trajectory`) ile birebir tutarlı; ilk duyuşta biraz akademik/fizik tınısı var.
  2. **yürütme izi** / **çalışma izi** — Ch.1–7'de çok doğal ve anlaşılır, ama Ch.8 RL'de `trajectory` (`yörünge`) ile köprü kurarken ayrım notu gerekir (`trace` = iz, `trajectory` = yörünge).
  3. **yürütme akışı** — doğal ama `iş akışı` (`workflow`) ile karışabilir.
- **Web araştırması (15 Aralık 2026):** [Google ADK](https://google.github.io/adk-docs/evaluate/#evaluate-trajectory-and-tool-use) `trajectory`yi ajanın izlediği adımlar dizisi olarak tanımlıyor. [LangSmith](https://www.langchain.com/blog/langsmith-trajectories-tracing) `trajectory` ile ajanın etkileşim ve eylemlerinin zaman sıralı görünümünü, `trace` ile zamanlama ve iç içe çağrıları da içeren ayrıntılı yürütme kaydını kastediyor. [Microsoft Learn Türkçe](https://learn.microsoft.com/tr-tr/Azure/foundry/observability/how-to/azure-developer-cli-evaluation) `traces` için **izler** diyor. Taranan Türkçe kaynaklarda ajan bağlamındaki `execution trajectory` için yerleşik tek bir karşılık bulunmadı.
- **Karar (15 Aralık 2026, kullanıcı onayı):** 1. bölümde **yürütme yörüngesi**; tanımda «ajanın görev boyunca gerçekleştirdiği adımlar ve bunların sonuçları» ile somutlaştırılır. [8. bölümde](../docs/zh/part02/chapter08.md) eğitim için örneklenen **yörünge** (`trajectory`, τ) ile Çince kaynaktaki terim bağı korunur. Kaynak `trace`yi ayrı bir gözlemlenebilirlik terimi olarak kullandığında **iz** kullanılır.

### Q-003 — `自主性` / `autonomy`
- **Bağlam:** Bölüm 1.4.2'de ajanın verilen hedef ve sınırlar içinde kendi kararını alıp uygulayabilmesi.
- **Web araştırması (16 Aralık 2026):** Akademik metinlerde **özerklik**, yazılım/AI mühendisliğinde ise **otonomi / otonom** (*otonom ajan*, *otonomi seviyesi*) baskın ve kitap boyunca (özellikle Ch.6–9) tek kökten tutarlı.
- **Karar (16 Aralık 2026, kullanıcı onayı):** **otonomi** (sıfat: **otonom**). Bölüm 1.4.2 güncellendi ve `GLOSSARY.md`'ye kilitlendi.

### Q-004 — `执行环境` / `execution environment`
- **Bağlam:** Bölüm 1.5.1'de araçların işlem yapabilmek için ihtiyaç duyduğu dosyalar, programlar ve dış hizmetler.
- **Web araştırması (16 Aralık 2026):** TDK bilişim terimleri ve Microsoft Learn Türkçe yerelleştirmelerinde **yürütme ortamı** en keskin teknik karşılık (`çalışma ortamı` geliştirme ortamıyla karışabiliyor).
- **Karar (16 Aralık 2026, kullanıcı onayı):** **yürütme ortamı** kilitlendi; buna karşılık düz `运行` (*run*) ve `execute` fiillerinde doğal Türkçe (`çalışma`, `çalıştırma`, `çalışma döngüsü`, `çalışma kaydı`) kullanılmasına karar verildi.
