# Terim Sözlüğü ve Kuralları (GLOSSARY.md)

Sözlük bölüm bölüm ilerledikçe büyür. Yalnızca **Kilitli Terimler** bağlayıcıdır; **Onay Bekleyen / Aday Terimler** kullanıcıyla netleştirilmeden kilitlenmez.

## 1. Terim Politikası (3 Katman)

1. **Katman 1 — Yerleşmiş Kavramsal Türkçe:** Günlük mühendislik ve akademik Türkçede doğal oturan kavramlar Türkçe yazılır (`ajan`, `araç`, `bağlam`, `bellek`, `bağlam penceresi`...).
2. **Katman 2 — İngilizce Kalır:** Sektörde herkesin İngilizce kullandığı mühendislik terimleri ve özel adlar çevrilmez (`token`, `prompt`, `cache`, `fine-tuning`, `MCP`, `RAG`, `function calling`...).
3. **Katman 3 — Bağlama Bağlı Terimler:** Aynı kaynak kelime farklı bölümlerde farklı anlamlara gelebilir. Sözlükteki karşılık **yalnızca belirtilen bağlamda** uygulanır; bağlam dışı dayatma yasaktır.

## 2. Yazım ve İlk Geçiş Kuralları

- **İngilizce terimlerin yazımı:** Düz yazı kullanılır (her geçişte italik yapılmaz). Türkçe ekler kesme işaretiyle ayrılır: `token'lar`, `prompt'u`, `cache'leme`, `fine-tuning'in`.
- **İlk geçişte parantez kuralı:**
  - Türkçeleştirilen ana kavramlarda ilk geçişte düz parantezle İngilizce karşılık verilir: `bağlam mühendisliği (Context Engineering)`, `ajan döngüsü (Agent Loop)`, `bağlam penceresi (context window)`.
  - Özel adlarda açılım orijinal bırakılır: `MCP (Model Context Protocol)` ("Model Bağlam Protokolü" diye çevrilmez).
  - Karşılığı yapay/gereksiz olan İngilizce terimlere parantez içinde Türkçe uydurulmaz (`token` için "jeton" yazılmaz).
- **Web doğrulama kuralı:** Yeni veya kulağa yabancı gelen bir teknik terim çıktığında, öneri getirmeden önce internette Türkçe AI/yazılım literatüründeki yerleşmiş kullanımlar araştırılır ve kullanıcıya seçeneklerle sunulur.

---

## 3. Kilitli Terimler (Bağlayıcı)

### Katman 1 — Türkçe Karşılıklar

| Kaynak (中文 / EN) | Türkçe | Bağlam / Not |
|---|---|---|
| 智能体 / agent | ajan | "etmen" değil |
| 智能体循环 / agent loop | ajan döngüsü | İlk geçişte: `ajan döngüsü (Agent Loop)` |
| 运行循环 / execution loop | çalışma döngüsü | Genel döngü anlatımında (`Agent Loop` bağlamında `ajan döngüsü`) |
| 运行记录 / execution log | çalışma kaydı | |
| 智能体系统 / agent system | ajan sistemi | |
| 环境 / environment | ortam | |
| 感知 / perception | algılama | |
| 思考 / thinking | düşünme | |
| 行动 / action | eylem | |
| 观察 / observation | gözlem | |
| 反馈 / feedback | geri bildirim | |
| 目标 / goal | hedef | |
| 工具 / tool | araç | |
| 工具请求 / tool request | araç isteği | |
| 工具调用 / tool call | araç çağrısı | |
| 工具结果 / tool result | araç sonucu | |
| 上下文 / context | bağlam | |
| 上下文窗口 / context window | bağlam penceresi | İlk geçişte: `bağlam penceresi (context window)` |
| 上下文工程 / context engineering | bağlam mühendisliği | İlk geçişte: `bağlam mühendisliği (Context Engineering)` |
| 记忆 / memory | bellek | "hafıza" değil; kısa/uzun süreli bellek, bellek sistemi |
| 工作流 / workflow | iş akışı | |
| 运行程序 / runner program | yürütücü program | Somut program; `Agent Harness` terimi programı ve onu destekleyen bileşenleri birlikte kapsar. |
| 智能体运行系统 / Agent Harness · Harness | yürütücü katman | İlk geçişte `yürütücü katman (Agent Harness)`. |
| 运行轨迹 / execution trajectory | yürütme yörüngesi | Ajanın bir görev boyunca gerçekleştirdiği adımlar ve bunların sonuçları. İngilizce referans Bölüm 1'de `execution trace` kullanır. |
| 执行环境 / execution environment | yürütme ortamı | Araçların işlem yapabilmek için ihtiyaç duyduğu dosyalar, programlar ve dış hizmetler (`Q-004`). |
| 自主性 / autonomy | otonomi | Sıfat olarak **otonom** (örn. `otonom ajan`, `yarı otonom`). `Q-003`. |
| 轨迹 / trajectory | yörünge | Bölüm 8'de pekiştirmeli öğrenme bağlamında (`τ`). Gözlemlenebilirlik anlamındaki `trace` için **iz** kullanılır. |
| 会话 / session | oturum | |
| 指令 / instruction | talimat | |
| 检索 / retrieval | erişim / arama | Bağlama göre: anlamsal arama (`语义检索`), bilgi erişimi |
| 大语言模型 / LLM | büyük dil modeli (LLM) | İlk geçişte açılımlı, sonra `LLM` |
| 策略 / strategy · policy | strateji / politika | **Bağlam kuralı:** Genel bağlamda **strateji**; yalnızca Ch.8 RL bağlamında **politika** |
| 自进化智能体 / self-evolving agent | kendi kendine evrilen ajan | İlk geçişte: `kendi kendine evrilen ajanlar (Self-Evolving Agents)` |
| 具身智能体 / embodied agent | bedenlenmiş ajan | İlk geçişte: `bedenlenmiş ajanlar (Embodied Agents)` (Türkçe literatürde yerleşik) |
| 混合检索 / hybrid retrieval | hibrit arama | İlk geçişte: `hibrit arama (hybrid retrieval)` |
| 重排 / reranking | yeniden sıralama | İlk geçişte: `yeniden sıralama (reranking)` |
| Agentic (başlık / sıfat) | `Agentic RL` / ajan tabanlı · agentic | Özel başlıklarda `Agentic RL` korunur; sıfat olarak "ajansal" kullanılmaz, bağlama göre `ajan tabanlı` veya `agentic` |

### Katman 2 — İngilizce Korunanlar

- `token`, `prompt`, `cache` (`KV cache`, `prefix cache`, `cache hit`), `fine-tuning` (`gözetimli fine-tuning (SFT)`), `embedding`, `sandbox`, `benchmark`, `checkpoint`, `latency`, `throughput`, `streaming`, `rollout`, `framework`, `container`, `fork`
- `function calling`, `chat completion`
- `MCP` (`MCP (Model Context Protocol)`), `RAG`, `Agent Skills`, `LLM`, `API`, `SDK`, `CLI`, `JSON`, `CI`
- Model adları, ürün adları, dosya yolları, kod tanımlayıcıları

---

## 4. Onay Bekleyen / Aday Terimler

Bu terimler henüz kilitlenmemiştir; karar defteri için bkz. `translation/QUERIES.md`.

| Kaynak (中文 / EN) | Öneri / Not | Durum |
|---|---|---|
| 取舍 / trade-off | Ch.1'de `ödün`, `README_TR.md`'de `ödünleşim` | Not alındı (`Q-005`, gerekirse sonradan sorgulanabilir) |
