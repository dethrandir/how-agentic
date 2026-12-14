# Çeviri İş Akışı (WORKFLOW.md)

Bu proje **dosya tabanlı ve ajan-bağımsız** tasarlanmıştır. Limit, oturum değişikliği veya araç geçişinde yeni ajan `AGENTS.md` ve `translation/` dosyalarını okuyarak kaldığı yerden devam eder.

## 1. Kapsam ve Sıra

- Çeviri **kitap sırasıyla** ve **bölüm bölüm uçtan uca** ilerler (`translation/PROGRESS.md` tablosundaki sırayla: `Project Overview` → `Preface` → `Companion Code` → `Ch.1–4` → `Part II Guide` → `Ch.5–10`).
- Bir bölüm yayın kalitesinde kapanmadan (insan okuması + revizyon + son kontrol) bir sonrakine geçilmez.
- **Bölüm bütünlüğü:** Varsayılan olarak bir bölüm alt başlıklara bölünmeden **tek bütün bağlamda** çevrilir (anlamsal süreklilik ve kavram bağları için). Yalnızca teknik çıktı sınırı gibi gerçek bir kısıt oluşursa kontrollü ve bağlamı koruyan devam/bölme yapılabilir.

## 2. Model Rolleri ve CLI Köprüsü

| Rol | Birincil Model / Araç | Not |
|---|---|---|
| Orkestrasyon & süreç takibi | Aktif oturumdaki herhangi bir ajan (`agy`, `opencode`, `claude`, `chatgpt`) | Dosya sözleşmesine göre ilerler |
| Ana çeviri | `openai/gpt-6.2-sol` | **Zorunlu kural:** Yalnızca `openai/...` sağlayıcısı; `opencode-go/...` yasak |
| Zor / muğlak kesitler | `openai/gpt-6.2-astra` / `openai/gpt-6.3-astra` veya kullanıcı müdahalesi | Yalnızca gerekince |
| Çapraz model QA (düşmanca inceleme) | Çeviriyi yapan modelden **farklı aile** (tercihen Gemini 4 Neon) | Aynı ailenin kör noktalarını yakalamak için |
| İnsan okuması & son onay | Kullanıcı (+ gerektiğinde ekip/arkadaşlar) | Tüm bölümler baştan sona okunur |

### CLI Köprü Örnekleri ve Rol Sınırı
Aktif ajan kendi oturumundan farklı bir modele ihtiyaç duyduğunda CLI üzerinden çağırabilir:
- OpenAI modelleri (`opencode` üzerinden): `opencode run --auto --archived -m openai/gpt-6.2-sol "..."` (asla `opencode-go/...` kullanma)
- Gemini 4 Neon (`agy` üzerinden): `agy --print --model <neon-model> "..."`
- **Özyineleme yasağı (Çevirmen İşçi sınırı):** CLI üzerinden çağrılan çevirmen işçi yalnızca Faz 2'yi (hedef dosyayı çevir + kendi yapı kontrolünü yap + yeni/belirsiz terim raporu ver) tamamlayıp çıkar. Başka bir CLI/QA ajanı (`agy`, `opencode` vb.) başlatmaz ve `PROGRESS.md`/`GLOSSARY.md`/`site.json` dosyalarına dokunmaz. Faz 1 web terim araştırmasını ve Faz 3 QA'yı orkestratör yönetir.

## 3. Bölüm Yaşam Döngüsü (5 Aşama)

Her sayfa/bölüm `translation/PROGRESS.md` içinde şu aşamalardan geçer:

1. **Ön Tarama (`hazirlik`)**
   - `docs/zh/` kaynak dosyasını ve karşılaştırma için `docs/en/` dosyasını oku.
   - Bölümdeki yeni/alışılmadık teknik terimleri, özel blokları (kod, örnek veri, trace, tablo, görsel) listele.
   - Alışılmadık terimler için **web araştırması** yap (Türkçe AI/yazılım literatüründe yerleşmiş karşılık var mı?).
   - Yeni aday terimleri `translation/GLOSSARY.md` (Aday bölümü) ve `translation/QUERIES.md` içine not et; kritik olanları çeviri öncesi kullanıcıyla netleştir.

2. **Çeviri (`taslak`)**
   - `STYLE.md` ve `GLOSSARY.md` kurallarıyla tam bölüm çevirisini üret (`openai/gpt-6.2-sol`).
   - Çevirmen, sözlükte olmayan yeni terimleri ve emin olmadığı cümleleri ayrıca raporlar (`translation/QUERIES.md`).

3. **Mekanik + Çapraz Model QA (`model-qa`)**
   - **Mekanik kontrol:** Başlık sayısı/seviyesi, `site.json` başlık eşleşmesi (`# <title>`), paragraf ve tablo yapısı, kod bloklarının bayt bayt eşitliği, satır içi HTML etiketleri (`<strong>`, `<em>`, `<sup>`, `<sub>`), görsel yolları ve alt metinleri, kaynakça künyeleri, Çince karakter sızıntısı (kod blokları dışında 0 olmalı).
   - **Çapraz model düşmanca review:** Farklı model ailesiyle `.agents/skills/how-agentic-translate/SKILL.md` içindeki C1–C7 ve Anti-Fabrication listesine göre kaynak (`zh`) + referans (`en`) + hedef (`tr`) karşılaştırması.
   - Net hatalar (must-fix) düzeltilir; yargı gerektiren maddeler `translation/QUERIES.md`'ye yazılır.

4. **İnsan Okuması (`insan-okuma`)**
   - Kullanıcı bölümü baştan sona okur (gerekirse `docs/en/` ile teyit eder).
   - Telefon/tablet rahatlığı için istenirse tek yönlü Google Doc veya yerel site önizlemesi (`python3 tools/build_site.py && python3 tools/serve.py`) üretilir.
   - Kullanıcının tüm notları doğrudan repodaki Markdown dosyasına işlenir.

5. **Revizyon & Kapanış (`tamamlandi`)**
   - İnsan okuması düzeltmeleri uygulanır; son bir hızlı doğrulama review'ı yapılır.
   - Yeni kesinleşen terimler `translation/GLOSSARY.md` Kilitli bölümüne taşınır. Önceki bir bölümü etkileyen terim değişikliği varsa `translation/PROGRESS.md` içindeki "Geri Dönülecek Tutarlılık Notları"na eklenir.
   - `python3 tools/check_site.py` ve `python3 tools/check_release.py` çalıştırılır.
   - `translation/PROGRESS.md` güncellenir ve `tr-work` branch'ine temiz bir commit atılır.

## 4. Kitap Sonu Tutarlılık Turu

Tüm bölümler tamamlandığında tek seferlik bir çapraz-bölüm taraması yapılır:
- `PROGRESS.md`'deki tüm geri dönüş notları kapatılır.
- Kilitli sözlükteki tüm terimlerin 14 sayfa boyunca tutarlılığı taranır.
- Tam site build ve release kontrolü (`build_site.py`, `check_release.py`) doğrulanır.

## 5. Git ve Upstream Senkronu

- `origin`: `https://github.com/dethrandir/how-agentic.git`
- `upstream`: `https://github.com/datawhalechina/how-agentic.git`
- Upstream güncellemelerini görmek için:
  ```bash
  git fetch upstream
  git log --oneline main..upstream/main
  ```
- `main` güncellendiğinde `docs/zh/` değişiklikleri incelenir; çevrilmiş bölümlere dokunan upstream düzenlemeleri `translation/PROGRESS.md`'ye senkron görevi olarak düşülür.
- **Upstream PR politikası:** Upstream PR'ı açılacaksa `main`'den yeni bir branch açılır ve sadece kitap dosyaları (`README_TR.md`, `docs/tr/`, `site.json`, varsa `tools/` değişikliği) alınır. `AGENTS.md`, `CLAUDE.md`, `.agents/`, `translation/` hiçbir PR'a dahil edilmez.
- **Bağımsız repo seçeneği:** Upstream Türkçe PR'ı kabul etmezse repo bağımsız Türkçe baskı reposuna ayrılır; `upstream` git remote'u korunarak kitap güncellemeleri takip edilmeye devam edilir.
