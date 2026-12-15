<div align='center'>
  <img src="./docs/assets/site/How-Agentic.png" alt="How-Agentic kapak görseli" width="100%">
  <h1>How-Agentic</h1>
  <h3>🐋 Sıfırdan Ajan Tasarlamak</h3>
  <p><em>Temel kavramlardan sistem kurmaya, bağlamı düzenlemekten ortamla etkileşime: Eyleme geçebilen ajanları anlayalım ve tasarlayalım.</em></p>
  <img src="https://img.shields.io/github/stars/datawhalechina/how-agentic?style=flat&logo=github" alt="GitHub yıldızları"/>
  <img src="https://img.shields.io/github/forks/datawhalechina/how-agentic?style=flat&logo=github" alt="GitHub fork sayısı"/>
  <a href="https://github.com/datawhalechina/how-agentic"><img src="https://img.shields.io/badge/GitHub-Project-blue?style=flat&logo=github" alt="GitHub projesi"></a>
  <a href="https://datawhalechina.github.io/how-agentic/en/"><img src="https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E9%98%85%E8%AF%BB-Online%20Reading-green?style=flat&logo=readthedocs&logoColor=white" alt="Çevrimiçi okuma"></a>
  <img src="https://visitor-badge.laobi.icu/badge?page_id=datawhalechina.how-agentic&left_color=%23555&right_color=%23007ec6" alt="Ziyaret sayısı">
</div>


## 🎯 Proje Hakkında

> <em>Datawhale'in açık kaynak projesi [Hello-Agents: Sıfırdan Ajan Geliştirmek](https://github.com/datawhalechina/hello-agents) ile tanışan birçok okur, konuyu daha derinlemesine ele almak istedi: Ajanlar neden eyleme geçebiliyor ve hangi araştırma alanları daha fazla incelenmeye değer? How-Agentic ile ajanları daha iyi anlamanıza yardımcı olmayı amaçlıyoruz.</em>

2025, “ajanların yılı” olarak anıldı. 2026'da ise ajanlarla ilgili pek çok uygulama ortaya çıktı. [Hello-Agents](https://github.com/datawhalechina/hello-agents), 2025'te ajanlarla ilgili temel bilgileri sistemli biçimde derledi. Mayıs 2026'da yayımlanan [Agent Learning Hub](https://github.com/datawhalechina/Agent-Learning-Hub) ise kısa bir öğrenme yol haritası ve açık kaynak proje dizini sundu. Bu çalışmaları How-Agentic ile sürdürerek 2026'da öne çıkan yeni konuları ve bunları örnekleyen uygulamaları ele almayı ve açık bir dille anlatmayı amaçlıyoruz.

Yapay zekâ araçlarıyla öğrenmek artık en kolay ve en verimli yol. Öyleyse bugün bir eğitim kitabı daha yazmanın ne anlamı var? <strong>How-Agentic: Sıfırdan Ajan Tasarlamak</strong> için <strong>öğrenme el kitabı</strong> demeyi tercih ediyoruz. Ajanlarla ilgili temel konuları kısa ve yalın bir dille, uygulamaya elverişli biçimde ele alıyoruz. İkinci kısımda bugün yaygın ilgi gören birkaç ajan uygulamasının nasıl geliştirildiğini ve hangi temel kavramlara dayandığını inceliyoruz. Öğrenirken <strong>yapay zekâ araçlarından yararlanarak öğrendiklerinizi uygulamanızı özellikle öneriyoruz</strong>.

## 📚 Hızlı Başlangıç

> **Proje sorumlusu**: Sizhou Chen (Datawhale üyesi · [GitHub](https://github.com/jjyaoao) · [RedNote](https://www.xiaohongshu.com/user/profile/67b9cc34000000000e013517))
>
> **Türkçe çeviri notu**: Bu Türkçe sürüm yapay zekâ destekli olarak üretilmekte ve ana dili Türkçe olan okurlar tarafından bölüm bölüm gözden geçirilmektedir.

<div align="center">
  <p>📖 <strong>Okuma seçenekleri:</strong> <a href="https://datawhalechina.github.io/how-agentic/en/">Çevrimiçi okuma (EN)</a> · <a href="https://datawhalechina.github.io/how-agentic/zh/">Çevrimiçi okuma (ZH)</a> · <a href="tools/README.md">Yerel okuma</a> &nbsp;｜&nbsp; 💬 <strong>Çalışma grubu:</strong> <a href="https://github.com/datawhalechina/how-agentic/issues/1">Grubun QR kodunu görüntüleyin</a></p>
</div>

## 📖 İçindekiler

<strong>İlk kısım ortak bir temel oluşturur; ikinci kısımda konular birbirinden bağımsız olarak ele alınır.</strong> İlk kısımda ajanlarla ilgili temel bilgileri sistemli biçimde ele alıyor, küçük deneylerle sistem tasarımındaki kararları ve ödünleşimleri uygulama üzerinden inceliyoruz. İkinci kısımda altı konuya odaklanıyoruz: ajan belleği, çok ajanlı iş birliği, kendi kendine evrilen ajanlar (Self-Evolving Agents), Agentic RL, bedenlenmiş ajanlar (Embodied Agents) ve Agent Infra. Her konuda baştan sona bir proje ve adım adım ilerleyen deneyler var. Genel bir bakış edindikten sonra ilginizi çeken konuya doğrudan geçip uygulamaları derinlemesine inceleyebilirsiniz.

<details open>
<summary><strong>I. Kısım: Ajanların Temelleri</strong></summary>

İlk dört bölümü sırasıyla okumanızı öneriyoruz. Aynı seyahat asistanını adım adım geliştirerek araçları düzenleme, bağlam yönetimi, bilgi erişimi ve bellek özellikleri ekliyoruz.

| Bölüm | Temel içerik | Uygulama |
| --- | --- | --- |
| [Bölüm 1: Ajanları Anlamak](docs/tr/part01/chapter01.md) | Modelin, araçların ve geri bildirimin sürekli işleyen bir ajan döngüsünü (Agent Loop) nasıl oluşturduğunu inceleyip sıfırdan bir seyahat asistanı geliştiriyoruz. | [Seyahat Asistanına Başlangıç](code/chapter01/README.md) |
| [Bölüm 2: Araçlar ve Yürütme](docs/tr/part01/chapter02.md) | Yürütücü katmanı (Agent Harness) ve hata sonrası toparlanma mekanizmalarını tasarlıyor; yerel araçları, MCP (Model Context Protocol) ve Agent Skills bileşenlerini sisteme bağlayıp gerektiğinde yüklüyoruz. | [Araçlar ve Eklentiler](code/chapter02/README.md) |
| [Bölüm 3: Bağlamı Anlamak](docs/tr/part01/chapter03.md) | Birden çok etkileşim turuna yayılan görev durumunu ve girdi bütçesini yönetiyor, sıkıştırılmış bağlamdan kaynak metne geri dönüyoruz. KV cache ve prefix cache'in nasıl yeniden kullanıldığını inceliyoruz. | [Bağlam Yönetimi](code/chapter03/README.md) |
| [Bölüm 4: Bilgi ve Bellek](docs/tr/part01/chapter04.md) | RAG ile hibrit arama (hybrid retrieval) ve yeniden sıralamayı (reranking), oturumlar arası tercih belleğiyle birleştiriyoruz. Böylece yanıtların dayandığı kaynakları izleyebiliyor ve tercihleri güncelleyebiliyoruz. | [Arama ve Bellek](code/chapter04/README.md) |

</details>

<details open>
<summary><strong>II. Kısım: Konu Bazında Tasarım ve Uygulama</strong></summary>

Ortak temelleri öğrendikten sonra ilginizi çeken herhangi bir bölümden başlayabilirsiniz. Okuma ve uygulama önerileri için [İkinci Kısım Rehberi](docs/tr/part02/introduction.md) sayfasına bakabilirsiniz.

| Bölüm | Temel içerik | Konu projesi |
| --- | --- | --- |
| [Bölüm 5: Ajan Belleği](docs/tr/part02/chapter05.md) | Uzun süreli belleğe sahip bir kişisel ajan geliştiriyoruz. Bellek kayıtlarının sürümlerini zamana göre yönetme ve özgün metne geri dönme özelliklerini ekliyor, belleği düzenlemesi için küçük bir modele fine-tuning uyguluyoruz. | [Feya Kişisel Asistanı](code/chapter05/README.md) |
| [Bölüm 6: Çok Ajanlı İş Birliği](docs/tr/part02/chapter06.md) | Sahne taslağı, yapım, inceleme ve ses görevlerini üstlenen ajanları koordine ederek kısa filmlerin otomatik üretimi ve kurgusu için bir iş akışı kuruyoruz. | [Gudang'ın Mutfağı](code/chapter06/README.md) |
| [Bölüm 7: Kendi Kendine Evrilen Ajanlar](docs/tr/part02/chapter07.md) | Etkileşimli bir kasaba oyunu geliştiriyoruz. Ajanlar kasaba sakinleriyle etkileşerek ve etkinlikler hazırlayarak deneyim biriktiriyor, becerilerini sürekli geliştiriyor. | [Fener Kasabası](code/chapter07/README.md) |
| [Bölüm 8: Agentic RL](docs/tr/part02/chapter08.md) | Hesap makinesi örneğindeki kapalı GRPO döngüsünden simüle edilmiş bir ürün iade ortamına geçiyoruz. Etkileşim yörüngeleri ve GiGPO ile karar politikalarını doğrudan eğitiyoruz. | [E-Ticaret Satış Sonrası Destek Asistanı](code/chapter08/README.md) |
| [Bölüm 9: Bedenlenmiş Ajanlar](docs/tr/part02/chapter09.md) | Simülasyondaki çift kollu bir robotu VLA ile yönlendirerek menüdeki yiyecekleri tabağa yerleştirmesini sağlıyoruz. Birden çok bakış açısından algılama, gösterimden öğrenme ve kapalı döngü kontrolünü uyguluyoruz. | [Robot Atıştırmalık Dükkânı](code/chapter09/README.md) |
| [Bölüm 10: Agent Infra](docs/tr/part02/chapter10.md) | Tarayıcıdan görüntülenebilen, sandbox içinde çalışan bir bilgisayarın yapısını inceliyoruz. Yürütme yalıtımı, kesinti sonrası kaldığı yerden devam etme, eşzamanlı görevleri zamanlama ve bütçe denetimini uyguluyoruz. | [Ajan Çalışma Tezgâhı](code/chapter10/README.md) |

</details>

### Uygulama Kodları ve Deneyler

Kitabın metni ile uygulama kodları ayrı düzenlenmiştir. Her bölüm için gerektiğinde ayrı bir ortam yapılandırabilir ve kodu bağımsız olarak çalıştırabilirsiniz. Ayrıntılar [Uygulama Kodları Rehberi](docs/tr/guide/code.md) sayfasında yer alır.

- **Yerel ortamda çalıştırma**: İlgili bölümün dizinindeki `README.md` dosyasını izleyerek ortamı yapılandırabilirsiniz. Bölüm harici dosya veya veri gerektiriyorsa [`resources/下载与放置.md`](resources/下载与放置.md) dosyasındaki adımları izleyip ortak kaynak paketini bir kez indirerek yerine yerleştirmeniz yeterli. Aynı paketi birden çok bölümde kullanabilirsiniz.
- **Bulutta çalıştırma (GPU gerektiren bölümler için önerilir)**: [AutoDL topluluk imajını](https://www.autodl.art/i/datawhalechina/how-agentic/how-agentic-lab-v1.0.1) doğrudan kullanabilirsiniz. İmaj, CPU/API ortamını, 5., 8. ve 9. bölümler için GPU ortamlarını ve ortak kaynak paketini hazır olarak içerir. Başlatma ve kullanım adımları [AutoDL Ortam Rehberi](deployment/autodl/README.md) sayfasında yer alır. AMD Radeon Cloud'a (W7900D 48GB container'ı ve her gün ücretsiz çevrimiçi Token Factory modelleri) kaydolma, kredi kullanımı ve herkese açık şablonları çalıştırma adımları için [AMD Hesaplama Desteği](deployment/amd/README_EN.md) sayfasına bakabilirsiniz.
- **Topluluk öğrenme aracı**: Topluluk üyelerinin bakımını üstlendiği bu görsel öğrenme aracı, ortam yapılandırması gerektirmez. [Çevrimiçi etkileşimli demoyu](https://liu567may.github.io/How-Agentic-Companion/) açarak kod çalıştırmadan ajanın yürütme sürecini tarayıcınızda adım adım yeniden oynatabilir, her adımın verilerini kaynak kodla karşılaştırabilirsiniz. Projeye [eşlik eden depodan](https://github.com/Liu567MAY/How-Agentic-Companion) ulaşabilirsiniz.

### PDF Sürümünü İndirme

***How-Agentic'in PDF sürümü tamamen açık kaynaklı ve ücretsizdir. Tanıtım hesaplarının PDF'e kendi filigranlarını ekleyip çok ajanlı sistemlere yeni başlayanlara satmasını önlemek için dosyaya okumayı engellemeyen bir Datawhale açık kaynak filigranı ekledik. Anlayışınız için teşekkür ederiz.***

> *How-Agentic PDF: [V1.0.0](https://github.com/datawhalechina/how-agentic/releases/tag/V1.0.0) yayımlandı (2026-12-09). [Çince sürümü indirin](https://github.com/datawhalechina/how-agentic/releases/download/V1.0.0/How-Agentic-V1.0.0-20261209.pdf) | [İngilizce sürümü indirin](https://github.com/datawhalechina/how-agentic/releases/download/V1.0.0/How-Agentic-EN-V1.0.0-20261209.pdf).*
>
> *How-Agentic PDF için Çin'deki indirme adresi: [https://www.datawhale.cn/learn/summary/449](https://www.datawhale.cn/learn/summary/449)*

## 💡 Nasıl Çalışmalı?

Bu projede temel ilkeleri mühendislik uygulamalarıyla birlikte ele alıyoruz. Başlamak için model eğitimi konusunda derin bilgiye veya belirli bir ajan framework'ünü önceden tanımaya gerek yok. Temel Python sözdizimini ve büyük dil modellerine (LLM) ilişkin temel kavramları bilmeniz, kod okurken ve geliştirirken yapay zekâ araçlarından yararlanmaya alışkın olmanız yeterli. Konuya yeni başlıyorsanız veya ajanları merak ediyorsanız ilk kısmın 1. bölümünden başlayabilirsiniz. Daha önce ajan uygulaması geliştirdiyseniz içindekilerden doğrudan ilgilendiğiniz mekanizmaya geçebilirsiniz. Sistem tasarımını daha derinlemesine incelemek isteyen lisans ve lisansüstü öğrencileri ile geliştiriciler, ilk kısmı öğrendikten sonra ikinci kısımdaki konulardan biriyle devam edebilir.

Kitap iki kısımdan oluşuyor.

- <strong>I. Kısım: Ajanların Temelleri.</strong> Adım adım geliştirdiğimiz bir seyahat asistanı üzerinden ajan döngüsü, yürütücü katman ve araç entegrasyonu, bağlam yönetimi, cache'i yeniden kullanma, RAG ve bellek gibi temel mekanizmaları sıfırdan ele alıyoruz. Böylece ajan sistemlerini anlamak ve tasarlamak için sağlam bir temel kuruyoruz.
- <strong>II. Kısım: Konu Bazında Tasarım ve Uygulama.</strong> Güncel altı konuya odaklanıyoruz: bellek, çok ajanlı iş birliği, kendi kendine evrim, Agentic RL, bedenlenmiş ajanlar ve Agent Infra. Her konu için baştan sona bir proje ve adım adım deneyler sunuyoruz. Böylece güncel ajan uygulamalarının nasıl tasarlandığını görebilir, bu uygulamaları yeniden geliştirmeyi deneyebilir ve sistem tasarımındaki ödünleşimleri değerlendirme becerisi kazanabilirsiniz.

Uygulamalar için kitabın çalıştırılabilir kodlarının tamamını `code/` dizininde sunuyoruz; bulutta kullanabileceğiniz imajları da hazırladık. Ortamı yapılandırırken, kaynak kodu anlamaya çalışırken veya hataları giderirken yapay zekâ araçlarından doğrudan yararlanmanızı öneriyoruz. Bu açık kaynaklı el kitabı gelişmeye devam ediyor. Sorularınızı GitHub'da bir Issue açarak iletebilir, görüş ve iyileştirmelerinizi PR yoluyla paylaşarak projeye katkıda bulunabilirsiniz.

## 🙏 Katkıda Bulunanlar

Sürekli gelişen bu açık kaynaklı el kitabına tüm okurları katkıda bulunmaya davet ediyoruz:

- Metinde veya kodda bir hatayla karşılaşırsanız ya da çalışırken bir sorunuz olursa ilgili bölümü belirterek [GitHub'da bir Issue](https://github.com/datawhalechina/how-agentic/issues/new/choose) açabilir, geri bildirimde bulunabilir ve konuyu tartışmaya açabilirsiniz.
- Kendi makalenizi tanıtmak, yeniden uyguladığınız bir yöntemi paylaşmak veya henüz ele alınmamış bir araştırma alanı açmak isterseniz [içeriğe katkı önerisi](https://github.com/datawhalechina/how-agentic/issues/new?template=03-co-creation.yml) gönderebilirsiniz. İkinci kısmı birlikte zenginleştirelim!

İçerik gönderme kuralları ve katkı yolları için [İkinci Kısım Rehberi](docs/tr/part02/introduction.md) ve [Katkı Rehberi](CONTRIBUTING.md) sayfalarına bakabilirsiniz.

### 🌍 Çeviriler

- 🇹🇷 **Türkçe** — [Çeviri sürüyor](https://github.com/datawhalechina/how-agentic/issues/15)

### Özel Teşekkür

Son olarak, projeye verdikleri destek için aşağıdaki kuruluşlara ve paydaşlara teşekkür ederiz. Sıralama öncelik belirtmez.

<div class="table-scroll">
<table class="supporters" width="100%">
  <tr>
    <td width="25%" align="center" valign="top">
      <a href="https://www.datawhale.cn/"><img src="docs/assets/supporters/datawhale.svg" alt="Datawhale logosu" width="180" height="72"></a>
      <p><strong>Datawhale</strong></p>
      <p>Açık kaynak ekosistemi için teşekkür ederiz.</p>
    </td>
    <td width="25%" align="center" valign="top">
      <a href="https://www.tup.tsinghua.edu.cn/"><img src="docs/assets/supporters/tsinghua-press.svg" alt="Tsinghua Üniversitesi Yayınevi logosu" width="180" height="72"></a>
      <p><strong>Tsinghua Üniversitesi Yayınevi</strong></p>
      <p>Yayın desteği için teşekkür ederiz.</p>
    </td>
    <td width="25%" align="center" valign="top">
      <a href="https://www.autodl.com/"><img src="docs/assets/supporters/autodl.svg" alt="AutoDL logosu" width="180" height="72"></a>
      <p><strong>AutoDL</strong></p>
      <p>Hesaplama kaynakları için teşekkür ederiz.</p>
    </td>
    <td width="25%" align="center" valign="top">
      <a href="https://www.amd.com/"><img src="docs/assets/supporters/aup.svg" alt="AMD Üniversite Programı (AUP) logosu" width="180" height="72"></a>
      <p><strong>AMD AUP</strong></p>
      <p>Hesaplama kaynakları için teşekkür ederiz.</p>
    </td>
  </tr>
</table>
</div>

- Projeye yardım ve destekleri için [@Sm1les](https://github.com/Sm1les) ile [@Kichi](https://github.com/isaacahahah)'ye teşekkür ederiz.
- Kitapta hatalar olabilir. Eleştiri ve düzeltmelerinizi GitHub'da Issue açarak paylaşabilirsiniz.
- Bu projeye katkıda bulunan tüm geliştiricilere teşekkür ederiz. ❤️

<!-- Depo herkese açıldıktan sonra profil görselinin src değeri https://contrib.rocks/image?repo=datawhalechina/how-agentic ile değiştirilebilir. Depo taşınırken repo parametresi ve katkıda bulunanlar listesinin bağlantısı da güncellenir. -->
<div align="center">
  <a href="https://github.com/datawhalechina/how-agentic/graphs/contributors"><img src="https://avatars.githubusercontent.com/u/88936287?v=4" alt="Katkıda bulunan jjyaoao" width="64" height="64"></a>
</div>

## 🎓 Atıf

How-Agentic araştırmanıza veya çalışmanıza katkı sağladıysa şu şekilde atıf yapabilirsiniz:

```bibtex
@misc{how_agentic2026,
  title  = {How-Agentic: Designing an AI Agent from Scratch},
  author = {Sizhou Chen},
  year   = {2026},
  url    = {https://github.com/datawhalechina/how-agentic},
  note   = {GitHub repository}
}
```


## 📜 Açık Kaynak Lisansı

Bu eser [Creative Commons Atıf–GayriTicari–AynıLisanslaPaylaş 4.0 Uluslararası Lisansı (CC BY-NC-SA 4.0)](LICENSE) ile lisanslanmıştır. [Resmî lisans özetine](https://creativecommons.org/licenses/by-nc-sa/4.0/) de bakabilirsiniz.

Depoda atıfta bulunulan veya yer verilen üçüncü taraf kodları, verileri, görselleri ve diğer içerikler kendi özgün lisanslarına ve atıf koşullarına tabidir. Bu projenin lisans bildirimi söz konusu özgün lisansların yerine geçmez.

---

<div align="center">
  <p><strong>🐋 How-Agentic - Sıfırdan Ajan Tasarlamak</strong></p>
  <p><em>Temel bilgilerden ajan tasarımı ve araştırmasına</em></p>
</div>
