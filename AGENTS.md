# How-Agentic Türkçe Çeviri Çalışma Rehberi (AGENTS.md)

Bu dosya, hangi araçtan (`agy`, `opencode`, `claude`, `chatgpt`) veya hangi modelden girilirse girilsin tüm ajanlar için tek giriş noktasıdır.

## 1. Oturuma Başlarken Okuma Sırası

Çeviri, denetim veya düzenleme yapmadan önce şu dosyaları sırasıyla oku:

1. `translation/PROGRESS.md` — Hangi bölümdeyiz, sıradaki adım ne, açık geri dönüş notu var mı?
2. `translation/WORKFLOW.md` — Bölüm bazlı iş akışı, model rolleri ve CLI köprü kuralları.
3. `translation/STYLE.md` — Ton, hitap, kip, kod/örnek veri/trace/görsel kuralları.
4. `translation/GLOSSARY.md` — Kilitli terimler ve onay bekleyen adaylar.
5. `translation/QUERIES.md` — Kullanıcı kararı bekleyen açık terim/cümle soruları.
6. `translation/SCHEDULE.md` — 5 haftalık çalışma takvimi (tarih/görev planı).
7. `.agents/skills/how-agentic-translate/SKILL.md` — Uygulama ve düşmanca QA kontrol listesi.

## 2. Temel Kurallar (Özet)

- **Branch disiplini:** Tüm çeviri ve yönetim çalışmaları `tr-work` branch'inde yapılır. `main` branch'i `upstream/main`'in temiz aynası olarak korunur.
- **Upstream PR temizliği:** `AGENTS.md`, `CLAUDE.md`, `.agents/` ve `translation/` dosyaları **hiçbir zaman** `datawhalechina/how-agentic` upstream PR'larına dahil edilmez. Upstream PR'ı açılacaksa `main`'den temiz bir PR branch'i oluşturulur ve yalnızca kitabın kendi dosyaları (`README_TR.md`, `docs/tr/`, `site.json`, gerekiyorsa `tools/` yaması) aktarılır.
- **`code/` dokunulmazlığı:** `code/` dizini tüm dil sürümleri (`zh`, `en`, `tr`) arasında ortaktır; çeviri çalışmalarında `code/` içindeki dosyalara (`A.md`, `B.md`, `.py` vb.) **asla dokunulmaz**.
- **Kaynak hiyerarşisi:** Ana kaynak `docs/zh/` (Çince orijinal). `docs/en/` yalnızca çapraz kontrol ve anlam teyidi için referanstır.
- **Tek kaynak kuralı:** Çevirinin tek gerçek kaynağı repodaki Markdown dosyalarıdır (`docs/tr/`, `README_TR.md`). Okuma kolaylığı için üretilen Google Doc veya önizleme dosyaları tek yönlüdür; düzeltmeler her zaman doğrudan Markdown'a işlenir.
- **Onaysız karar yok:** Yeni/tartışmalı terimleri, büyük üslup değişikliklerini veya sözlük kilitlerini kullanıcıyla konuşmadan kesinleşmiş gibi işleme; `translation/QUERIES.md` dosyasına seçenekleriyle kaydet.
- **Sağlayıcı kuralı:** OpenAI modelleri (`gpt-6.2-sol`, `gpt-6.2-astra`, `gpt-6.3-astra`) her zaman `openai/...` sağlayıcısı üzerinden çağrılır; `opencode-go/...` kullanılmaz.
- **Doğrulama kapısı:** Bir bölüm tamamlandı işaretlenmeden önce `python3 tools/check_site.py` ve `python3 tools/check_release.py` temiz geçmelidir (`site.json`'a `tr` eklendiği andan itibaren tüm başlık/link/görsel kontrolleri bu betiklerle doğrulanır).
