# How-Agentic Türkçe Çeviri — 5 Haftalık Çalışma Takvimi

**Dönem:** 15 Aralık 2026 – 18 Ocak 2027 (5 Hafta)  
**Google Doc:** https://docs.google.com/document/d/1g9eBLnsOj5_ALRdBRnO0rSnGTcnzlLNvuUREVNs0EZY/edit  
**Google Calendar:** `How-Agentic Türkçe Çeviri` (`53b478e2449579050d86ba3f73cf12f29c2fa94c383889849a258a05d10843f3@group.calendar.google.com`, 24 etkinlik)  
**Toplam Yük:** ~100.800 kelime, 90 şekil, 139 kod bloğu (~417 kitap sayfası / ~288 A4)  
**Çalışma Prensibi:** Bölüm bölüm uçtan uca (Ön tarama + web terim araştırması → `gpt-6.2-sol` çeviri → Gemini 4 Neon C1–C7 QA → İnsan okuması → Revizyon + `check_release.py` + commit).  
**Not:** Mevcut 22:05–23:05 toplantılarıyla çakışmayacak şekilde hafta içi 19:00 başlangıçlı, hafta sonu 14:00 başlangıçlı planlanmıştır. **31 Aralık – 1 Ocak** yılbaşı molasıdır.

---

## Hafta 1 (15–20 Aralık 2026) — Giriş Paketi + Üst Kısım Başlangıcı (~68 sf)

| Tarih | Saat | Birim | Aşama & Günlük Görev | Tahmini Yük |
|---|---|---|---|---|
| **15 Ara Sal** | 19:00–20:30 | Giriş Paketi (`Project Overview` + `Preface` + `Code`) | `Q-001` (`harness`) & `Q-002` (`execution trajectory`) kararları → `README_TR.md`, `docs/tr/preface.md`, `docs/tr/guide/code.md` çeviri + QA + okuma + kapanış | ~11 sf / 1.5 sa |
| **16 Ara Çar** | 19:00–20:30 | **Ch.1** — Understanding Agents | Ön tarama + web terim araştırması → `gpt-6.2-sol` tam bölüm çevirisi → C1–C7 QA → okuma kopyası | ~24 sf / 1.5 sa |
| **17 Ara Per** | 19:00–21:00 | **Ch.1** — Understanding Agents | Baştan sona okuma, notlar, revizyon, son review, `check_release.py` ve commit | ~24 sf / 2 sa |
| **18 Ara Cum** | 19:00–20:30 | **Ch.2** — Tools and Execution | Ön tarama + web terim araştırması → `gpt-6.2-sol` çeviri → C1–C7 QA → okuma kopyası | ~33 sf / 1.5 sa |
| **19 Ara Cmt** | 14:00–16:30 | **Ch.2** — Tools and Execution | Baştan sona okuma, notlar, revizyon, son review, `check_release.py` ve commit | ~33 sf / 2.5 sa |
| *20 Ara Paz* | — | Dinlenme / Tampon | Gerekirse sarkma telafisi | — |

---

## Hafta 2 (21–27 Aralık 2026) — Üst Kısım Tamamlanıyor (~76 sf)

| Tarih | Saat | Birim | Aşama & Günlük Görev | Tahmini Yük |
|---|---|---|---|---|
| **21 Ara Pzt** | 19:00–20:30 | **Ch.3** — Understanding Context | Ön tarama + web terim araştırması → `gpt-6.2-sol` çeviri (gerekirse zor kesitler Astra) → C1–C7 QA | ~38 sf / 1.5 sa |
| **22 Ara Sal** | 19:00–21:30 | **Ch.3** — Understanding Context | Baştan sona okuma (yoğun teknik bölüm), notlar, revizyon ve commit | ~38 sf / 2.5 sa |
| *23 Ara Çar* | — | Dinlenme / Tampon | — | — |
| **24 Ara Per** | 19:00–20:30 | **Ch.4** — Knowledge and Memory | Ön tarama + web terim araştırması → `gpt-6.2-sol` çeviri → C1–C7 QA | ~38 sf / 1.5 sa |
| *25 Ara Cum* | — | Dinlenme / Tampon | — | — |
| **26 Ara Cmt** | 14:00–16:30 | **Ch.4** — Knowledge and Memory | Baştan sona okuma, revizyon, commit + **Üst Kısım (Ch.1–4) ara sözlük kontrolü** | ~38 sf / 2.5 sa |
| *27 Ara Paz* | — | Dinlenme / Tampon | — | — |

---

## Hafta 3 (28 Aralık 2026 – 3 Ocak 2027) — Alt Kısım Başlıyor + Yılbaşı Molası (~101 sf)

| Tarih | Saat | Birim | Aşama & Günlük Görev | Tahmini Yük |
|---|---|---|---|---|
| **28 Ara Pzt** | 19:00–20:45 | `Part II Guide` + **Ch.5** — Agent Memory | En uzun bölüm (57 sf): ön tarama + web terim araştırması → çeviri → C1–C7 QA | ~57 sf / 1.75 sa |
| **29 Ara Sal** | 19:00–21:00 | `Part II Guide` + **Ch.5** (Okuma 1/2) | `Part II Guide` + Ch.5 ilk yarının sindire sindire okunması ve notlar | ~28 sf / 2 sa |
| **30 Ara Çar** | 19:00–21:00 | **Ch.5** (Okuma 2/2 + Kapanış) | Ch.5 ikinci yarı okuma, tüm notların işlenmesi, revizyon ve commit | ~29 sf / 2 sa |
| *31 Ara Per – 1 Oca Cum* | — | **Yılbaşı Molası** | Çeviri çalışması yok | — |
| **2 Oca Cmt** | 14:00–15:30 | **Ch.6** — Multi-Agent Collaboration | Ön tarama + web terim araştırması → `gpt-6.2-sol` çeviri → C1–C7 QA | ~44 sf / 1.5 sa |
| **3 Oca Paz** | 14:00–16:30 | **Ch.6** — Multi-Agent Collaboration | Baştan sona okuma, notlar, revizyon ve commit | ~44 sf / 2.5 sa |

---

## Hafta 4 (4–10 Ocak 2027) — Alt Kısım Orta Blok (~86 sf)

| Tarih | Saat | Birim | Aşama & Günlük Görev | Tahmini Yük |
|---|---|---|---|---|
| *4 Oca Pzt* | — | Dinlenme / Tampon | — | — |
| **5 Oca Sal** | 19:00–20:30 | **Ch.7** — Self-Evolving Agents | Ön tarama + web terim araştırması → `gpt-6.2-sol` çeviri (zor kesitlerde Astra) → C1–C7 QA | ~42 sf / 1.5 sa |
| **6 Oca Çar** | 19:00–21:30 | **Ch.7** — Self-Evolving Agents | Baştan sona okuma, notlar, revizyon ve commit | ~42 sf / 2.5 sa |
| *7 Oca Per* | — | Dinlenme / Tampon | — | — |
| **8 Oca Cum** | 19:00–20:30 | **Ch.8** — Agentic RL | Ön tarama (RL terimleri: `politika`, `ödül`, `rollout` teyidi) → çeviri → C1–C7 QA | ~44 sf / 1.5 sa |
| **9 Oca Cmt** | 14:00–17:00 | **Ch.8** — Agentic RL | Baştan sona okuma (kavramsal/matematik yoğun), notlar, revizyon ve commit | ~44 sf / 3 sa |
| *10 Oca Paz* | — | Dinlenme / Tampon | — | — |

---

## Hafta 5 (11–18 Ocak 2027) — Son İki Bölüm + Tüm Kitap Finali (~86 sf + Final)

| Tarih | Saat | Birim | Aşama & Günlük Görev | Tahmini Yük |
|---|---|---|---|---|
| **11 Oca Pzt** | 19:00–20:30 | **Ch.9** — Embodied Agents | Ön tarama (embodied/robotik terim araştırması) → `gpt-6.2-sol` çeviri → C1–C7 QA | ~45 sf / 1.5 sa |
| **12 Oca Sal** | 19:00–21:30 | **Ch.9** — Embodied Agents | Baştan sona okuma, notlar, revizyon ve commit | ~45 sf / 2.5 sa |
| *13 Oca Çar* | — | Dinlenme / Tampon | — | — |
| **14 Oca Per** | 19:00–20:30 | **Ch.10** — Agent Infra | Ön tarama + web terim araştırması → `gpt-6.2-sol` çeviri → C1–C7 QA | ~41 sf / 1.5 sa |
| **15 Oca Cum** | 19:00–21:30 | **Ch.10** — Agent Infra | Baştan sona okuma, notlar, revizyon ve commit | ~41 sf / 2.5 sa |
| *16 Oca Cmt* | — | Dinlenme / Tampon | — | — |
| **17 Oca Paz** | 14:00–16:30 | **Tüm Kitap Tutarlılık Taraması** | `PROGRESS.md` geri dönüş notları + `GLOSSARY.md` tüm kitap çapraz taraması + upstream senkron kontrolü | 2.5 sa |
| **18 Oca Pzt** | 19:00–21:00 | **Yayın / PR Finali** | `site.json` + `build_site.py` + `check_release.py` tam doğrulama, yerel site kontrolü, PR veya bağımsız yayın çıkışı | 2 sa |

---

## Günlük Çalışma Şablonu (Hızlı Hatırlatma)

1. **Çeviri & QA Günü (~1.5 sa):** Ajanı aç (`~/how-agentic`, `tr-work` branch) → ön tarama + yeni terim kararları → `gpt-6.2-sol` tam bölüm çevirisi → Gemini 4 Neon C1–C7 QA → okuma kopyası.
2. **Okuma & Kapanış Günü (~2–2.5 sa):** Bölümü baştan sona oku (gerektiğinde `docs/en/` teyidi) → notları Markdown'a işle → son review → `GLOSSARY.md` & `PROGRESS.md` güncelle → `check_release.py` → commit & push.
