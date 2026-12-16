# Çeviri İlerleme Takibi (PROGRESS.md)

**Aktif Branch:** `tr-work`  
**Aktif Birim:** `chapter01` — Ajanları Anlamak (`docs/tr/part01/chapter01.md`); kullanıcı okuması ve revizyonu tamamlandı (`2026-12-16`), ekip/arkadaş incelemesi sonrası ilk upstream PR'a hazır.  
**Upstream Issue:** [datawhalechina/how-agentic#15](https://github.com/datawhalechina/how-agentic/issues/15) (`jjyaoao` doğrudan ana repoya PR'ı onayladı, çok dilli okuyucu menüsü yayında)  
**Son Upstream Senkronu:** `upstream/main` (`5926145`)

## Durum Kodları

- `bekliyor` — Henüz başlanmadı
- `hazirlik` — Ön tarama ve web terim araştırması yapılıyor
- `taslak` — İlk çeviri (Sol 6.2) üretildi
- `model-qa` — Mekanik kontrol + çapraz model review sürüyor
- `insan-okuma` — Kullanıcı okuması bekleniyor
- `tamamlandi` — Revizyon, son review ve `check_release.py` geçti, commit'lendi

## Bölüm Durum Tablosu (Kitap Sırası)

| # | Slug | Bölüm (EN) | Kaynak (`zh`) | Referans (`en`) | Hedef (`tr`) | Durum | Not |
|---|---|---|---|---|---|---|---|
| 1 | `project` | Project Overview | `README.md` | `README_EN.md` | `README_TR.md` | `tamamlandi` | Dry-run + C1–C7 QA + insan onayı tamam (`2026-12-14`) |
| 2 | `preface` | Preface | `docs/zh/preface.md` | `docs/en/preface.md` | `docs/tr/preface.md` | `tamamlandi` | Yapı kontrolü, Gemini Neon C1–C7 denetimi ve son okuma onayı tamam (`2026-12-15`) |
| 3 | `code` | Companion Code | `code/README.md` | `docs/en/guide/code.md` | `docs/tr/guide/code.md` | `tamamlandi` | Yapı ve bağlantı kontrolleri, Gemini Neon C1–C7 denetimi ve son okuma onayı tamam (`2026-12-15`) |
| 4 | `chapter01` | Ch. 1 Understanding Agents | `docs/zh/part01/chapter01.md` | `docs/en/part01/chapter01.md` | `docs/tr/part01/chapter01.md` | `insan-okuma` | Kullanıcı okuması, `Q-003`/`Q-004`, `yürütme/çalışma` ve `#` yorum revizyonları tamam (`2026-12-16`); ekip incelemesi & ilk PR bekleniyor |
| 5 | `chapter02` | Ch. 2 Tools and Execution | `docs/zh/part01/chapter02.md` | `docs/en/part01/chapter02.md` | `docs/tr/part01/chapter02.md` | `bekliyor` | |
| 6 | `chapter03` | Ch. 3 Understanding Context | `docs/zh/part01/chapter03.md` | `docs/en/part01/chapter03.md` | `docs/tr/part01/chapter03.md` | `bekliyor` | |
| 7 | `chapter04` | Ch. 4 Knowledge and Memory | `docs/zh/part01/chapter04.md` | `docs/en/part01/chapter04.md` | `docs/tr/part01/chapter04.md` | `bekliyor` | |
| 8 | `part02` | Part II Guide | `docs/zh/part02/introduction.md` | `docs/en/part02/introduction.md` | `docs/tr/part02/introduction.md` | `bekliyor` | |
| 9 | `chapter05` | Ch. 5 Agent Memory | `docs/zh/part02/chapter05.md` | `docs/en/part02/chapter05.md` | `docs/tr/part02/chapter05.md` | `bekliyor` | |
| 10 | `chapter06` | Ch. 6 Multi-Agent Collaboration | `docs/zh/part02/chapter06.md` | `docs/en/part02/chapter06.md` | `docs/tr/part02/chapter06.md` | `bekliyor` | |
| 11 | `chapter07` | Ch. 7 Self-Evolving Agents | `docs/zh/part02/chapter07.md` | `docs/en/part02/chapter07.md` | `docs/tr/part02/chapter07.md` | `bekliyor` | |
| 12 | `chapter08` | Ch. 8 Agentic RL | `docs/zh/part02/chapter08.md` | `docs/en/part02/chapter08.md` | `docs/tr/part02/chapter08.md` | `bekliyor` | |
| 13 | `chapter09` | Ch. 9 Embodied Agents | `docs/zh/part02/chapter09.md` | `docs/en/part02/chapter09.md` | `docs/tr/part02/chapter09.md` | `bekliyor` | |
| 14 | `chapter10` | Ch. 10 Agent Infra | `docs/zh/part02/chapter10.md` | `docs/en/part02/chapter10.md` | `docs/tr/part02/chapter10.md` | `bekliyor` | |

## Geri Dönülecek Tutarlılık Notları

*(Sonraki bölümlerde kesinleşip önceki tamamlanmış bölümleri etkileyen terim/stil güncellemeleri buraya eklenir.)*

- **Çevrimiçi `/tr/` okuma linki:** Türkçe web sitesi yayına alındığında `README_TR.md` rozeti ve "Okuma seçenekleri" satırına `/tr/` linki eklenecek.

## Upstream Senkron Notları

*(Upstream `docs/zh/` değişiklikleri olduğunda hangi Türkçe bölümlerin güncellenmesi gerektiği buraya yazılır.)*

- Henüz yok.
