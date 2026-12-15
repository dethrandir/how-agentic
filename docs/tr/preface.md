# Önsöz

Son birkaç yılda büyük dil modelleri (LLM) yazılım geliştirmede yeni bir yol açtı. Doğal dil daha genel amaçlı bir etkileşim arayüzüne dönüştükçe giderek daha çok geliştirici şu soruyu sormaya başladı: Bir model soruları yanıtlamanın ötesine geçip hedefleri anlayabiliyor, adımları planlayabiliyor, araçları çağırabiliyor, aldığı geri bildirimi izleyebiliyor ve görevi adım adım ilerletebiliyorsa nasıl bir sistem ortaya çıkar?

Hello-Agents'ta ajanları uygulama açısından ele aldık: Hazır bir LLM'in araçlar, bellek, protokoller ve çok ajanlı iş birliği framework'leriyle nasıl bütünleştirildiğini ve böylece bir mühendislik sistemi içinde eyleme geçebilen bir ajan gibi nasıl davrandığını gördük. Bu yaklaşımın yanıtladığı temel soru şuydu: “Modelleri kullanarak nasıl ajan uygulamaları geliştiririz?”

How-Agentic'te bir adım daha ileri gidip hem sistem tasarımını hem de araştırmayı ilgilendiren bir soruya yanıt arıyoruz: Eylemlerini sürdürebilen bir ajan sistemini hangi mekanizmalar birlikte oluşturur ve bu mekanizmaların hangi yönleri daha fazla araştırmaya değer?

Framework API'leri, prompt şablonları, araç kaydı ve iş akışı orkestrasyonu sayesinde nispeten kısa sürede bir ajan kurabiliyoruz. Ancak ajanın neden belli bir biçimde davrandığını, bir adımda neden başarısız olduğunu ve nasıl iyileştirilebileceğini açıklamak için model, bağlam, bellek, araçlar ve çalışma zamanı sistemi arasındaki ilişkileri görmek gerekiyor. Bu ilişkileri açıklığa kavuşturarak somut uygulamaların ardındaki tasarım gerekçelerini anlaşılır ve karşılaştırılabilir kılmak istiyoruz.

Yapay zekâ araçlarının bu kadar yaygınlaştığı günümüzde How-Agentic'i özlü, uygulamaya dönük bir öğrenme kılavuzu olarak yazmak istiyoruz. Kılavuz, her şeyi kapsayan bir ansiklopedi olmayı hedeflemiyor. Güncel ajan teknolojilerinin ve öne çıkan uygulamaların gelişimini izleyerek temel ilkeleri, tasarım ödünleşimlerini ve uygulamalı deneyleri açık bir öğrenme rotasında bir araya getiriyor. Bu kılavuzun, çalışan bir ajan kurduktan sonra onun davranışını adım adım anlamanıza ve bu anlayışla kendi tasarım kararlarınızı vermenize yardımcı olmasını umuyoruz.

## Okurlara Öneriler

Bu projede temel ilkeleri mühendislik uygulamalarıyla birlikte ele alıyoruz. Okumaya başlamak için model eğitimi konusunda derin bir birikime veya belirli bir ajan framework'ünü önceden tanımaya gerek yok. Temel Python sözdizimini ve LLM'lerle ilgili temel kavramları bilmeniz, kod okurken ve yazılım geliştirirken yapay zekâ araçlarından yararlanmaya alışkın olmanız yeterli. Konuya yeni başlıyorsanız veya ajanları merak ediyorsanız ilk kısmın 1. bölümünden başlayabilirsiniz. Daha önce ajan uygulaması geliştirdiyseniz içindekilerden doğrudan ilgilendiğiniz mekanizmaya geçebilirsiniz. Sistem tasarımını daha derinlemesine incelemek isteyen üniversite öğrencileri, lisansüstü öğrenciler ve geliştiriciler, ilk kısımdaki konulara hâkim olduktan sonra ikinci kısımdaki konulardan biriyle devam edebilir.

Kitap iki kısımdan oluşuyor.

- **I. Kısım: Ajanların Temelleri.** Adım adım geliştirdiğimiz bir seyahat asistanı üzerinden ajan döngüsü (Agent Loop), yürütücü katman (Agent Harness) ve araç entegrasyonu, bağlam yönetimi, cache'in yeniden kullanımı, RAG ve bellek gibi temel mekanizmaları sıfırdan ele alıyoruz. Böylece ajan sistemlerini anlamak ve tasarlamak için sağlam bir temel oluşturabilirsiniz.
- **II. Kısım: Konu Bazında Tasarım ve Uygulama.** İlgi gören altı alana odaklanıyoruz: bellek, çok ajanlı iş birliği, kendi kendine evrim, Agentic RL, bedenlenmiş ajanlar (Embodied Agents) ve Agent Infra. Her konuda baştan sona bir proje ve projenin parçalarını inceleyen deneyler sunuyoruz. Böylece güncel ajan uygulamalarının nasıl tasarlandığını anlayabilir, bunları uygulamalı olarak yeniden oluşturma deneyimi kazanabilir ve sistem tasarımındaki ödünleşimleri değerlendirme becerinizi geliştirebilirsiniz.

Uygulamalar için kitabın çalıştırılabilir kodlarının tamamını `code/` dizininde sunuyoruz. Bunlara eşlik eden bulut imajlarını da hazırladık. Ortamı yapılandırırken, kaynak kodu anlamaya çalışırken veya hataları giderirken doğrudan yapay zekâ araçlarından yararlanmanızı öneriyoruz. Bu açık kaynaklı kılavuz gelişmeye devam ediyor. GitHub'da bir Issue açarak sorularınızı iletebilir, düşüncelerinizi ve iyileştirmelerinizi PR yoluyla paylaşarak projenin gelişimine katkıda bulunabilirsiniz!
