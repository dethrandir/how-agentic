# Uygulama Kodları Rehberi

Kitabın ana metni kavramları ve tasarım kararlarının gerekçelerini açıklar; kitaba eşlik eden kodlar, bu tasarımların eksiksiz ve çalıştırılabilir uygulamalarını sunar. Önce projenin tamamını edinin, ardından `code/` dizinini açın: `chapter01` 1. bölüme, `chapter02` 2. bölüme karşılık gelir; diğer bölümler de aynı sırayı izler. Her bölümün kök dizinindeki `README.md`, uygulamaya başlamak için gereken ortam koşullarını, deney kaynaklarını ve başlatma komutlarını bir araya getirir.

## Okumadan Uygulamaya

Birinci bölümde ajan döngüsünü (Agent Loop) doğrudan Python ile yazıyoruz; böylece her model çağrısını ve her aracın çalıştırılmasını adım adım görebilirsiniz. 2. bölümden 4. bölüme kadar aynı döngüyü kullanıyor; araç yönetimini, bağlamın düzenlenmesini, bilgi erişimini ve bellek mekanizmalarını aşamalı olarak ekliyoruz. Her bölümün uygulaması eksiksizdir ve bağımlılıkları ayrı yapılandırılır. Böylece önceki bölümü çalıştırmadan istediğiniz bölümü kurup çalıştırabilirsiniz.

Uygulamaya bölümün ana örneğini çalıştırarak başlamanızı öneririz. Modelin aldığı girdileri, gönderdiği araç isteklerini ve programın döndürdüğü sonuçları ana metinle karşılaştırın. Bölümdeki ayrıntılı deneylere geçtiğinizde, yönergeleri izleyerek her seferinde tek bir koşulu değiştirin ve sistemin davranışının buna bağlı olarak nasıl değiştiğini gözlemleyin. Kodun nasıl çalıştığını önce görsel olarak anlamak isterseniz topluluğun katkısıyla hazırlanan [çevrimiçi etkileşimli demoyu](https://liu567may.github.io/How-Agentic-Companion/) ([eşlik eden depo](https://github.com/Liu567MAY/How-Agentic-Companion)) kullanarak tarayıcınızda her adımın verilerini kaynak kodla karşılaştırabilirsiniz.

> **Dil notu:** `code/` dizini tüm dil sürümleri (Çince, İngilizce ve Türkçe) arasında ortaktır. Bu yüzden örnek kodu çalıştırdığınızda örnek belgeler (`A.md`, `B.md`), hata mesajları ve model çıktısı özgün Çince hâliyle görünür; kitap metnindeki örnek içerikler, kod yorumları ve yürütme yörüngesi okuma kolaylığı için Türkçeleştirilmiştir. Deneyi yerel kopyanızda Türkçe çıktıyla denemek isterseniz `TASK` metnine `"Yanıtı Türkçe yaz."` ifadesini ekleyebilirsiniz.

## Çalıştırmadan Önce

Temel Python örnekleri varsayılan olarak Python 3.13 kullanır. Her bölüm için ayrı bir ortam hazırlanır. Model eğitimi ve robot simülasyonu gibi özel deneylerde ilgili rehberde belirtilen sürümleri ve bağımlılıkları kullanın. Windows, macOS ve Linux arasındaki uygulama farkları da her bölümün rehberinde açıklanır.

Bölümü seçtikten sonra hazırlığı aşağıdaki sırayla yapabilirsiniz. Kitabın tüm bağımlılıklarını baştan kurmanız gerekmez.

1. **Ortamı yapılandırın.** Bölümün `README.md` dosyasından ortam rehberine gidin, bir sanal ortam oluşturun ve bağımlılıkları kurun. Model API'si gerektiren deneylerde yönergelere göre yerel kimlik bilgilerini yapılandırın. Yerel model gerektiren deneylerde ise belirtilen sürümün ağırlıklarını indirin ve donanım gereksinimlerini kontrol edin.
2. **Kaynakları hazırlayın.** Bölüm harici kaynaklar gerektiriyorsa [İndirme ve Yerleştirme](../../../resources/下载与放置.md) rehberini izleyerek ortak kaynak paketini indirin. Paketteki `resources` klasörünü proje kök dizinine, `code` ile aynı düzeye çıkarın. Paketi ModelScope veya Hugging Face üzerinden indirebilirsiniz; tek indirme birden fazla bölüm için yeterlidir. Kaynakların hangi amaçla kullanıldığı her bölümün `MATERIALS.md` dosyasında açıklanır.
3. **Deneyi başlatın.** Kaynaklar doğrulamadan geçince bölümün `README.md` dosyasına dönün. Komutta belirtilen proje veya deney dizinine geçip deneyi çalıştırın. Başlatma noktası deneyden deneye değişir; ilgili deneyin rehberini izleyin.

Kaynak paketini hazırladıktan sonra dizin yapısı şöyle görünür:

```text
how-agentic/
├── code/                   # Programlar ve bölüm bazında çalıştırma rehberleri
└── resources/              # Paketten çıkarılan ortak kaynaklar
    ├── 下载与放置.md
    └── MANIFEST.json
```

Proje kök dizininde `python code/materials.py` komutunu çalıştırın. Terminalde `材料准备完成` (“Kaynaklar hazır”) ibaresini görmeniz, paketin eksiksiz ve sürümünün uyumlu olduğunu gösterir. Program, kaynakları beklenen konumdan otomatik olarak okur; kaynak koddaki yolları elle değiştirmeniz gerekmez. Bu kontrol, bağımlılıkların kurulmasının, modelin indirilmesinin veya API yapılandırmasının yerini tutmaz.

Ortak kaynak paketi, daha önce yürütülen deneylerin kayıtlarını, yapımda kullanılan bazı içerikleri ve sabit eğitim verilerini içerir. Model ağırlıkları ayrıca indirilir. 5, 8 ve 9. bölümlerin eğitilmiş modelleri hem ModelScope hem de Hugging Face üzerinden sunulur. Gerektikçe her bölümün ortam rehberini izleyerek bu modelleri edinebilirsiniz. Kitaptaki görseller ve örnek videolar GitHub deposunda zaten yer alır. Yalnızca kitabı okuyacaksanız kaynak paketini indirmeniz gerekmez. Tüm API anahtarlarını yerel yapılandırmada saklayın ve depoya göndermeyin.

## Bölüm Seçimi

| Bölüm | Tam Proje ve Deneyler | Temel Uygulama Konuları | Çalıştırma Koşulları |
| --- | --- | --- | --- |
| Bölüm 1: Ajanları Anlamak | [Seyahat Asistanına Başlangıç](../../../code/chapter01/README.md) | Sıfırdan bir seyahat asistanı ve sürekli işleyen bir ajan döngüsü oluşturma | CPU + model API'si |
| Bölüm 2: Araçlar ve Yürütme | [Araçlar ve Eklentiler](../../../code/chapter02/README.md) | Yürütücü katmanı (Agent Harness) kurma; yerel araçları, MCP (Model Context Protocol) ve Agent Skills'i bağlama | CPU + model, arama ve harita API'leri |
| Bölüm 3: Bağlamı Anlamak | [Bağlam Yönetimi](../../../code/chapter03/README.md) | Birden çok etkileşim turunda durum yönetimi, girdi bütçesi, sıkıştırılmış bağlamdan kaynak metne dönme, KV cache ve prefix cache | CPU + model API'si (yerel cache deneyleri dahil) |
| Bölüm 4: Bilgi ve Bellek | [Arama ve Bellek](../../../code/chapter04/README.md) | RAG ile hibrit aramayı (hybrid retrieval) ve yeniden sıralamayı (reranking) oturumlar arası tercih belleğiyle birleştirme | CPU + model API'si (yerel arama modeli dahil) |
| Bölüm 5: Ajan Belleği | [Feya Kişisel Asistanı](../../../code/chapter05/README.md) | Bellek kayıtlarını zamana göre sürümleme, özgün metne dönme ve belleği düzenlemesi için küçük bir modele fine-tuning uygulama | CPU + model API'si (5-5 numaralı deney için GPU gerekir) |
| Bölüm 6: Çok Ajanlı İş Birliği | [Gudang'ın Mutfağı](../../../code/chapter06/README.md) | Kısa filmleri otomatik olarak üretmek ve kurgulamak için farklı rollerin iş birliğini düzenleme | CPU + metin, görsel ve video API'leri |
| Bölüm 7: Kendi Kendine Evrilen Ajanlar (Self-Evolving Agents) | [Fener Kasabası](../../../code/chapter07/README.md) | Etkileşimli bir kasaba ortamında deneyim biriktirme ve becerilerin sürekli evrimi | CPU + model API'si |
| Bölüm 8: Agentic RL | [E-Ticaret Satış Sonrası Destek Asistanı](../../../code/chapter08/README.md) | Hesap makinesi örneğinde kapalı GRPO döngüsü, simüle edilmiş ürün iade ortamı ve GiGPO ile politika eğitimi | Linux üzerinde GPU (ortam kontrolü için CPU yeterli) |
| Bölüm 9: Bedenlenmiş Ajanlar (Embodied Agents) | [Robot Atıştırmalık Dükkânı](../../../code/chapter09/README.md) | Simülasyondaki çift kollu robotta birden çok bakış açısından algılama, VLA eğitimi ve kapalı döngü kontrolü | GPU ile eğitim + yerel simülasyon ve render ortamı |
| Bölüm 10: Agent Infra | [Ajan Çalışma Tezgâhı](../../../code/chapter10/README.md) | Tarayıcıdan görüntülenebilen sandbox bilgisayarı, kesinti sonrası kaldığı yerden devam etme, eşzamanlı görevleri zamanlama ve bütçe denetimi | Docker sandbox + model API'si |

## Bulut İşlem Kapasitesi

### AutoDL İmajı

GPU veya daha karmaşık bir bağımlılık kurulumu gerektiren deneyler için kullanıma hazır AutoDL topluluk imajını doğrudan kullanabilirsiniz. Dilerseniz bölüm rehberlerini izleyerek ortamı kendi bilgisayarınızda veya başka bir bulut ortamında kurabilirsiniz.

- **Tek tıklamayla örnek oluşturma**: [AutoDL topluluk imajı (`how-agentic-lab-v1.0.1`)](https://www.autodl.art/i/datawhalechina/how-agentic/how-agentic-lab-v1.0.1)
- **Ortam açıklamaları ve kontrol betikleri**: [AutoDL Ortam Rehberi](../../../deployment/autodl/README.md) ve [Hızlı Başlangıç](../../../deployment/autodl/开始使用.md) sayfalarına bakın.
- **Kapsam**: İmajda CPU ve API ortamları, 5, 8 ve 9. bölümlerin GPU eğitim ortamlarına ait sıkıştırılmış paketler ve ortak deney kaynakları hazır gelir. İmaj Docker'ı, 10. bölümün sandbox ortamını ve 9. bölümün fizik simülasyonu ile etkileşimli render ortamını içermez. Bu bölümleri yerel veya bağımsız ortam rehberlerini izleyerek çalıştırın.

Bulut örneğini oluşturmadan önce ilgili bölümün GPU belleği ve veri diski kapasitesi gereksinimlerini kontrol edin. GPU ile eğitim yapılan deneylerde önce GPU'suz modda kaynakları hazırlamanızı, ardından GPU'yu etkinleştirip deneyi çalıştırmanızı öneririz. Böylece indirme sırasında işlem maliyetini düşürebilirsiniz.

### AMD İşlem Kapasitesi Desteği (Radeon Cloud + Token Factory)

- **Görselli kullanım rehberi**: [AMD Radeon Cloud İşlem Kapasitesi ve Model Kullanım Rehberi](../../../deployment/amd/README_EN.md)
- **Tek tıklamayla başlatma şablonu**: [Radeon Cloud Galerisi'nde (şablon kütüphanesi)](https://developer.amd.com.cn/radeon/gallery?source=91kadjjnI) bu eğitimin şablonunu başlatarak [`deployment/amd/quickstart.ipynb`](../../../deployment/amd/quickstart.ipynb) not defterini açabilirsiniz.
- **Bölüm desteği**: [Bölüm ve Deney Kapsamı tablosuna](../../../deployment/amd/README_EN.md#chapter--experiment-coverage) bakın.
