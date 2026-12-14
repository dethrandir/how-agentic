# Çeviri İlerleme Takibi (PROGRESS.md)

**Aktif Branch:** `tr-work`  
**Aktif Birim:** Kurulum tamamlandı — ilk çeviri (`Project Overview`) kullanıcı onayıyla başlayacak.  
**Upstream Issue:** [datawhalechina/how-agentic#15](https://github.com/datawhalechina/how-agentic/issues/15) (açık, yanıt bekleniyor)  
**Son Upstream Senkronu:** `upstream/main` başlangıç noktası (`V1.0.0` / kurulum anı)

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
| 1 | `project` | Project Overview | `README.md` | `README_EN.md` | `README_TR.md` | `bekliyor` | Sıradaki ilk birim |
| 2 | `preface` | Preface | `docs/zh/preface.md` | `docs/en/preface.md` | `docs/tr/preface.md` | `bekliyor` | |
| 3 | `code` | Companion Code | `code/README.md` | `docs/en/guide/code.md` | `docs/tr/guide/code.md` | `bekliyor` | |
| 4 | `chapter01` | Ch. 1 Understanding Agents | `docs/zh/part01/chapter01.md` | `docs/en/part01/chapter01.md` | `docs/tr/part01/chapter01.md` | `bekliyor` | Eski deneme `~/how-agentic-tr/` altında arşiv |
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

- Henüz yok.

## Upstream Senkron Notları

*(Upstream `docs/zh/` değişiklikleri olduğunda hangi Türkçe bölümlerin güncellenmesi gerektiği buraya yazılır.)*

- Henüz yok.
