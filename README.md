# 1. GİRİŞ

Yazılım geliştirme süreçlerinde yalnızca uygulamanın çalışır durumda olması yeterli değildir. Kaynak kodun güvenli, sürdürülebilir, okunabilir ve belirli kalite standartlarına uygun olması da önem taşımaktadır.

Geliştirme sürecinde yapılan hatalar, güvenlik açıkları, karmaşık kod yapıları ve bakım maliyetini artıran uygulamalar zaman içerisinde yazılım kalitesini olumsuz etkileyebilmektedir.

Bu problemlerin erken aşamada tespit edilebilmesi için statik kod analizi araçlarından yararlanılmaktadır.

SonarQube, yazılım projelerinin kaynak kodlarını analiz ederek kod kalitesi ve güvenliğiyle ilgili problemleri tespit eden bir platformdur. Geliştirme ve CI/CD süreçlerine entegre edilerek kod içerisindeki sorunların otomatik olarak belirlenmesini ve takip edilmesini sağlar.

Bu dokümanda SonarQube'un temel çalışma prensibi, mimarisi, analiz yetenekleri, önemli bileşenleri ve GitHub Actions gibi CI/CD platformlarıyla entegrasyonu incelenmiştir. Ayrıca mevcut SPM projesi açısından kullanım alanları değerlendirilmiştir.
