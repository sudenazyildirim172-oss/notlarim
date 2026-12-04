# 1.Ubuntu
## Linux ve Ubuntu nedir? "LTS" ne demek?
### Linux: 
Donanım ile yazılımı birbirine bağlayan açık kaynaklı ve ücretsiz bir çekirdektir. Bilgisayarın işlemci, bellek ve depolama gibi donanım kaynaklarını yönetir ve uygulamaların donanımla iletişim kurmasını sağlar. Sunucular, bulut altyapıları, süper bilgisayarlar, akıllı televizyonlar, ağ cihazları ve masaüstü sistemler dahil pek çok alanda kullanılır.
### Ubuntu:
Linux çekirdeğine sahip ek olarak masaüstü ortamı, paket yöneticileri ve günlük kullanıma hazır araçlar sunar. 
### Temel Fark ve Kullanım Örnekleri:
Linux, motor ve şasi gibi temel altyapıdır; Ubuntu ise bu altyapıyı hazır araçlar ve arayüzle sürücüye hazır hale getiren tamamlanmış bir otomobil gibidir. 
## 2. Ubuntu 20.04, 22.04, 24.04 arasındaki fark nedir ve destek süreleri nedir?
Her iki yılda bir nisan ayında yayınlanan, 5 yıl standart güvenlik desteği sunan Uzun Süreli Destek sürümleridir. Aralarındaki temel farklar çekirdek sürümleri, masaüstü arayüzleri, varsayılan yazılım paketleri ve destek takvimleridir.
### Linux Çekirdeği (Kernel):
20.04 sürümü Linux5.4 kullanırken, 22.04 sürümü Linux 5.15 ile gelir. 24.04 ise doğrudan Linux 6.8 çekirdeği sayesinde modern işlemci ve ekran kartlarında çok daha yüksek performans ve donanım uyumluluğunu sunar.
### Masaüstü Arayüzü:
20.04 GNOME 3.36, 22.04 GNOME 42 kullanır. 24.04 ise performans iyileştirmeleri ve modern bildirim/pencere yönetimi sunan GNOME 46 arayüzü ile gelir.
### Paket yönetimi ve Uygulama Merkezi:
22.04 ile birlikte Firefox gibi temel uygulamalar Snap paketleri olarak sunulmaya başlanmıştır. 24.04 sürümünde ise Flutter tabanlı çok daha hızlı bir App Center ve yeni sistem yükleyicisi standart hale gelmiştir.
### Geliştirici Araçları ve Sunucu Paketleri:
20.04'te Python 3.8 ve OpenSSL 1.1.1 yer alırken; 22.04 sürümü Python 3.10 ve OpenSSL 3.0'a geçmiştir. 24.04 ise Python 3.12, PHP 8.3, PostgreSQL 16 ve .NET8 gibi güncel yazılım yığınlarını doğrudan destekler.
### Güvenlik:
24.04 sürümü, eski 32-bit time_t kısıtlamasını aşarak "2038 Yılı Sorunu"na karşı tam koruma sağlar ve doanım tabanlı tam disk şifreleme seçenekleri sunar.
## Robotik ve Otonom Araçlarda Neden Linux Kullanılır?
Açık kaynaklı olması, yüksek esnekliği, donanım uyumluluğu ve ROS ekosistemiyle tam uyumu nedeniyle tercih edilir.
## Windows'un Yanına Ubuntu Nasıl Kurulur (Dual Boot)? Kaç GB Alan Gerekir?
Windows'un yanına Dual Boot olarak Ubuntu kurmak için en az 25 GB boş disk alanı gerekir; rahat kullanım, uygulama ve dosya depolama için 40-50 GB veya daha fazla alan ayırmanız önerilir.
### Dual Boot Kurulum Adımları
Windows'ta disk bölme (Disk Yönetimi) ile boş alan ayrılır, Ubuntu ISO dosyası Rufus vb. ile USB belleğe yazılır ve bilgisayar USB'den başlatılarak (BIOS/Boot menüsü) ayrılan alana kurulur. ROS ve Docker projeleri için en az **40-50 GB** (rahat çalışmak için 60-80 GB) alan ayırmak gerekir.
## Ubuntu Sürümleri Arasında Geçiş Yapılabilir mi?

Evet yapılabilir, ancak geçişin yönüne göre yöntem değişir. Mevcut sürümden bir sonraki sürüme veya bir LTS sürümünden sonraki LTS sürümüne geçiş desteklenir. LTS sürümleri 5 yıl güvenlik desteği verirken ara sürümler 9 ay desteklenir. İhtiyaca göre ara sürümleri takip edecek şekilde yapılandırma yapılabilir. Doğrudan "eski sürüme düşürme" (downgrade) desteklenmez; eski bir sürüme geçmek için genellikle yedek alıp temiz kurulum gerekir. 

## Kurulumdan Önce Neden Yedek Alınır?
Olası bir hata durumunda veri kaybını önlemek ve sistemi eski çalışan haline geri döndürmektir.
# 2. ROS
## ROS Nedir? Temel Kavramlar (Node, Topic, Publisher/Subscriber, Package) 
ROS, robot yazılımları geliştirmek için kullanılan açık kaynaklı bir ara katman ve kütüphaneler bütünüdür.
### Node(Düğüm):
Tek bir spesifik görevi yerine getiren çalıştırılabilir program parçalarıdır. Karmaşık bir robot sistemi, birbirinden bağımsız çalışan onlarca küçük düğüme bölünür. Bir düğüm çöktüğünde tüm sistem durmaz; sadece o modül yeniden başlatılabilir.
### Topic(Konu):
Düğümlerin birbiriyle sürekli ve tek yönlü veri alışverişi yapmasını sağlayan iletişim kanallarıdır. İsimlendirilmiş bir veri yolu gibi düşünülebilir. Veriler belirli bir mesaj tipinde taşınır.
### Publisher(Yayıncı) ve Subscriber(Abone):
Düğümlerin Topic'ler üzerinden nasıl haberleştiğini belirleyen rollerdir. Bu yapı sayesinde düğümler birbirini tanımadan veri paylaşabilir.
#### Publisher (Yayıncı):
Belirli bir Topic'e sürekli veri gönderen düğümdür. Veriyi kimin algıladığıyla ilgilenmez. 
#### Subscriber(Abone): 
İlgilendiği bir Topic'i dinleyen ve oraya veri geldikçe alıp işleyen düğümdür. 
### Package (Paket):
ROS yazılımlarının en temel organizasyon ve dağıtım birimidir. İçerisinde düğümlerin kaynak kodlarını yapılandırma dosyalarını, mesaj tanımlarını ve bağımlılık bilgilerini barındıran klasör yapısıdır. Geliştirilen kodların başka projelere kolayca taşınmasını ve başkalarıyla paylaşılmasını sağlar.
Özet Akış Şeması

- **Package** içindeki kodlar derlenir/çalıştırılır ve **Node**'lar ayağa kalkar.

- Sensör **Node**'u (**Publisher** rolüyle) okuduğu veriyi bir **Topic**'e basar.

- Karar mekanizması **Node**'u (**Subscriber** rolüyle) bu **Topic**'i dinler, veriyi alır ve robotu hareket ettirir.
## ROS1 ve ROS2 Arasındaki Temel Farklar:
ROS1 ve ROS2 arasındaki temel farklar mimari, gerçek zamanlı performans, güvenlik, çoklu robot desteği ve platform uyumluluğu alanlarında yoğunlaşır. ROS1 akademik araştırmalar için tasarlanmışken, ROS2 endüstriyel üretim standartlarına uygun olarak sıfırdan geliştirilmiştir.

ROS1'de tüm düğümlerin birbirini bulması için roscore çalışmak zorundadır. Mater çökerse sistem durur. ROS2, endüstriyel bir standart olan DDS kullanır; düğümler birbirini otomatik keşfeder ve tek bir hata noktası ortadan kalkar.
ROS1 güvenilir ama gecikmeye açık TCP bağlantısına dayanır. ROS2, Wİ-Fİ gibi kararsız kablosuz ağlarda bile veri akışını yönetmek için "en iyi çaba" (best-effort) veya "güvenilir" (reliable) gibi Qos ayarları sunar.
ROS1 sadece standart işletim sistemlerinde çalışır ve mikrodenetleyicilerle doğrudan haberleşemez. ROS2, gerçek zamanlı kısıtlamalara uyabilir ve micro-ROS aracılığıyla doğrudan mikrodenetleyiciler üzerinde çalışabilir.
ROS1 ağındaki verilere dışarıdan müdahale etmek veya dinlemek kolaydır. ROS2, düğümler arası iletişimi şifreleyen ve yetkisiz erişimi engelleyen yerleşik güvenlik araçlarına sahiptir.
## ROS Sürümleri ve Ubuntu Eşleşme Tablosu:
| ROS Sürümü | Versiyon | Uyumlu Ubuntu Sürümü | Destek Bitiş Tarihi (EOL) |
| :--------- | :------- | :------------------- | :------------------------ |
| Noetic     | ROS 1    | Ubuntu 20.04         | Mayıs 2025                |
| Foxy       | ROS 2    | Ubuntu 20.04         | Haziran 2023              |
| Galactic   | ROS 2    | Ubuntu 20.04         | Kasım 2022                |
| Humble     | ROS 2    | Ubuntu 22.04         | Mayıs 2027 (LTS)          |
| Iron       | ROS 2    | Ubuntu 22.04         | Kasım 2024                |
| Jazzy      | ROS 2    | Ubuntu 24.04         | Mayıs 2029 (LTS)          |
| Kilted     | ROS 2    | Ubuntu 24.04         | Kasım 2026                |
| Lyrical    | ROS 2    | Ubuntu 26.04         | Mayıs 2031 (LTS)          |
Ubuntu 20.04+ ROS Noetic veya ROS 2 Foxy
Ubuntu 22.04+ ROS 2 Humble 
Ubuntu 24.04+ ROS2 Jazzy
# 3. Gazebo ve RViz
## Gazebo Nedir? Ne İşe Yarar?
Gazebo, gerçekçi 3 boyutlu robot simülasyonları yapmaya yarayan açık kaynaklı bir yazılımdır. Robotların fizik kuralları, sensör verileri ve çevre etkileşimiyle sanal ortamda test etmeyi sağlar. Donanım hasarı ve yüksek maliyet riski olmadan algoritma geliştirmeye yardımcı olur.
## RViz Nedir, Ne İşe Yarar? Gazebo'dan Farkı Nedir?
ROS tabanlı projelerde robot modellerini, sensör verilerini ve algoritmaların ürettiği bilgileri 3 boyutlu olarak görselleştirmeye yarayan bir arayüz aracıdır. Gazebo ise yerçekimi, çarpışma ve sürtünme gibi fizik kurallarını ve sensör davranışlarını sanal ortamda taklit eden bir 3D robot simülatördür.
RViz, fizik simülasyonu yapmadan robotun "dünyayı nasıl algıladığını" ve yazılımların ne ürettiğini gösterir.
#### Sensör verilerini görselleştirme:
LİDAR taramaları, nokta bulutları, kamera görüntüleri ve IMU verilerini ekrana çizer.
#### Harita ve rota takibi:
SLAM ile oluşturulan haritaları, robotun konumunu ve planlanan hareket rotalarını gösterir.
#### Model ve eklem inceleme:
URDF robot modellerini ve koordinat dönüşümlerini kontrol etmeye yardımcı olur.
#### Hata ayıklama ve test:
Algılama, haritalama ve navigasyon algoritmalarının çıktısını hem simülasyonda hem de gerçek robotlarda anlık izlemeyi sağlar.
### Gazebo'dan Farkı Nedir?
Temel fark, Gazebo'nun fiziksel dünyayı ve gerçekte neler olduğunu simüle etmesi, RViz'in ise ROS mesajlarından gelen verileri görselleştirmesidir. Gazebo yerçekimi, kütle, sürtünme ve çarpışmaları hesaplar; RViz'de fizik simülasyonu yoktur. Gazebo sanal sensör verisi ve robot hareketi üretir; RViz ise ister Gazebo'dan ister gerçek donanımdan gelen ROS topic verilerini görüntüler. Gazebo fiziksel davranışları ve ortam etkileşimini test etmek için kullanırken; RViz algoritmaların nasıl çalıştığını izlemek ve analiz etmek için kullanılır. İkisi çoğu zaman birlikte kullanılır.
- **ROS 2 Humble:** Gazebo Classic 11 veya Gazebo Fortress ile eşleşir.
    
- **ROS 2 Jazzy:** Gazebo Harmonic ile eşleşir.
## Otonom Araç Geliştirirken İkisi Birlikte Nasıl Kullanılır?
Otonom araç geliştirme sürecinde Gazebı ve RViz, geliştiricilerinin ekranında yan yana çalışan ve biri "gerçek fiziksel dünyayı", diğeri ise "aracın beyninin o dünyayı nasıl algıladığını" gösteren iki temel araçtır. Gazebo aracın ve çevresinin fiziksel simülasyonunu üretip sensör verilerini ROS'a aktarırken, RViz bu verileri ve aracın ürettiği otonom sürüş kararlarını 3 boyutlu olarak görselleştirerek hata ayıklamanızı sağlar.
#### İkili arasındaki veri akışı nasıl çalışır?
Gazebo ve RViz doğrudan birbirine bağlanmaz; aralarındaki iletişimi arka planda ROS/ROS 2 sağlar.
1. **Gazebo (Veri Üretici):** Sanal aracın üzerindeki LİDAR, kamera, IMU ve tekerlek enkoderlerini simüle eder. Fizik motoru burada çalışır. Üretilen ham veriler ros_gz_bridge aracılığıya ROS topic'lerine basılır. 
2. **Otonom Algoritmalar(Beyin):** Yazdığınız SLAM, nesne tanıma veya rota planlama düğümleri bu topic'leri dinler; çevrenin haritasını çıkarır ve gidilecek rotayı hesaplar.
3. **RViz (Gözlemci):** Hem Gazebo'dan gelen ham sensör verilerini hem de algoritmalarınızın ürettiği harita, rota ve koordinat ekseni (TF) verilerini dinleyerek çizer.
#### Geliştirirken Hangi Ekrana Neden Bakılır?
### Geliştirirken Hangi Ekrana Neden Bakılır?
- **Gazebo Ekranına Bakılır:** Aracın gerçekten engellere çarpıp çarpmadığını, tekerleklerin kayıp kaymadığını, süspansiyon ve fizik kurallarının doğru çalışıp çalışmadığını kontrol etmek için bakılır. (Özetle: *Gerçek dünyada ne oluyor?* sorusunun cevabıdır.)
- **RViz Ekranına Bakılır:** LiDAR ışınlarının engeli doğru görüp görmediğini, oluşturulan haritanın kayıp kaymadığını ve aracın çizdiği rotanın mantıklı olup olmadığını incelemek için bakılır. (Özetle: *Aracın beyni dünyayı nasıl algılıyor?* sorusunun cevabıdır.)
- **Birlikte Kontrol (Hata Ayıklama):** Örneğin Gazebo'da aracın önünde duvar görünüyorken RViz ekranında o duvar görünmüyorsa, fizikte değil sensör ayarlarında veya ROS topic bağlantısında bir sorun olduğu hemen anlaşılır.
#### Birlikte Kullanılırken Dikkat Edilmesi Gereken 3 Kritik Kural:
1. **Simülasyon Zamanı:** Gzebo gerçek dünyadan daha yavaş veya hızlı çalışabilir. RViz'in sensör verilerini ve hareketli parçaları senkronize çizebilmesi için hem algoritmalarınızda hem de RViz başlatılırken use_sim_time:=true parametresi mutlaka aktif edilmelidir.
2. **Sabit Çerçeve Seçimi:** RViz açıldığında verilerin ekranda kaymadan görünmesi için sol menüdeki Global Options -> Fixed Frame ayarının Gazebo'daki referans ekseniyle eşleşmesi gerekir.
3. **Performans Yönetimi:** Gazebo 3D fizik ve ışıklandırma hesapladığı için GPU'yu yoğun kullanır. Bilgisayarınız kasarsa, Gazebo'nun arayüzünü kapatıp arka planda fizik motorunu çalıştırabilir, tüm görsel takibi hafif bir araç olan RViz üzerinden yapabilirsiniz.
# 4. Docker
## Docker Nedir? Neden Kullanılır?
Docker, uygulamaları ve tüm bağımlılıklarını (kütüphane, ayar dosyaları, çalışma zamanı vb.) "konteyner" adı verilen izole ve taşınabilir paketler halinde çalıştırmayı sağlayan açık kaynaklı bir plartformdur.
### Temel Kavramlar:
#### Image (İmaj):
Uygulamanın çalışması için gereken kod, kütüphane ve ayarları barındıran salt okunur şablondur.
#### Container (Konteyner):
Bir imajın çalıştırılmış, canlı ve izole halidir.
#### Dockerfile:
Bir imajın adım adım nasıl oluşturulacağını tanımlayan metin dosyasıdır.
#### Docker Hub:
Hazır imajların paylaşıldığı ve indirildiği çevrimiçi depodur.
### Neden Kullanılır?
1. **Ortam Tutarlılığı Sağlar:**
	Geliştiricinin bilgisayarında, test sunucusunda ve canlı sistemde uygulamanın birebir aynı şekilde çalışmasını garanti eder.
2. **Hafif ve Hızlıdır:**
	Geleneksel sanal makineler gibi her uygulama için ayrı bir işletim sistemi kurmaz; ana makinenin işletim sistemi çekirdeğini paylaşarak saniyeler içinde başlar ve çok az kaynak tüketir.
3. **İzolasyon Sunar**
	Aynı sunucu üzerinde çalışan farklı uygulamalar ve farklı kütüphane sürümleri birbirini etkilemez veya çakışmaz
4. **Kolay Taşınabilirlik ve Ölçekleme:**
	Hazırlanan konteynerler AWS, Azure, Google Cloud gibi bulut plartformalarına veya başka sunuculara saniyeler içinde taşınabilir ve trafik arttığında kolayca çoğalabilir.
5. **Hızlı Kurulum:**
	Veri tabanı veya web sunucusu gibi araçları tek tek kurup yapılandırmak yerine, tek bir komutla hazır konteyner olarak ayağa kaldırmayı sağlar.
### Docker ve Sanal Makine Farkı:
![[Pasted image 20261204203015.png]]
 
## Image, Container ve Dockerfile Farkı:
Dockerfile bir talimat metni, Image bu talimatlardan üretilen değiştirilemez paket, Container ise bu paketin çalışan canlı halidir.
Sürecin en başında yer alan Dockerfile, uygulamanızın hangi ortamda, hangi kütüphanelerle çalışacağını adım adım tarif eden düz bir metin dosyasıdır. Bu metin dosyasını derlediğinizde uygulamanın kodlarını ve tüm bağımlılıklarını içinde barındıran, salt okunur ve taşınabilir bir kalıp olan Docker Image ortaya çıkar. Son aşamada bu kalıbı çalıştırdığınızda ise bellekte izole bir çalışma alanı açılarak Docker Container oluşur; yani statik durumdaki Image artık çalışan, üzerinde anlık işlemler yapılabilen canlı bir uygulamaya dönüşür ve tek bir Image kullanılarak birbirinden bağımsız çok sayıda Container aynı anda ayağa kaldırılabilir.
## Kurulum Araştırması:
- **Docker Desktop:** Windows, macOS ve Linux için grafik arayüzlü (GUI) uygulamadır. Resmi sitesinden indirilen kurulum dosyası çalıştırılarak (Windows'ta WSL 2 altyapısını kullanarak) kolayca kurulur.
    
- **Docker Engine (Ubuntu Terminal):** Sunucularda ve Ubuntu'da arayüzsüz, doğrudan terminalden Docker'ın resmi paket deposu (`apt` repository) sisteme eklenip `sudo apt install docker-ce docker-ce-cli containerd.io` komutlarıyla kurulur.
## *docker run hello-world* Komutu:
Docker kurulumunun sorunsuz çalışıp çalışmadığını test eden ilk doğrulama komutudur. Yerel bilgisayarda hello-world imjını arar, bulamazsa Docker Hub'dan otomatik indirir, bir konteyner içinde çalıştırıp ekrana "Hello from Docker!" mesajı basar ve kapanır.
# 5. Temel Terminal Komutları
## Ubuntu Komutları:
- 'pwd': O an terminalde hangi klasörün içinde bulunduğunun tam yolunu ekrana yazdırır.
- 'ls': Bulunduğun klasördeki dosya ve alt klasörleri gösterir.
- 'cd': Klasörler arasında geçiş yapmanı sağlar.
- 'mkdir': Yeni bir klasör oluşturur.
- 'cp': Dosya ve klasör kopyalar.
- 'mv': Dosya/klasör taşır veya adını değişir.
- 'rm': Dosya veya klasör siler.
- 'cat': Bir soyanın içeriğini doğrudan terminal ekranına yazdırır.
- 'nano': Terminal içinde çalışan basit bir metin editörüdür; dosya açıp düzenlemeni sağlar.
- 'sudo apt update': Sistemdeki paket listesini ve güncel sürüm bilgilerini internetten yeniler.
- 'sudo apt install': Belirtilen yazılımı veya paketi  yönetici yetkisiyle indirip sisteme kurar.
## ROS 2 Komutları:
- 'source /opt /ros/<sürüm>/setup.bash': ROS2 ortam değişkenlerini ve komutlarını o terminal penceresine tanıtır/aktif eder.
- 'ros2 run <paket_adi> <dugum_adı>': Belirtilen paketin içindeki belirli bir düğümü çalıştırır.
- 'ros2 node list': O an sistemde aktif olarak çalışan tüm düğümlerin isimlerini listeler.
- 'ros2 topic list': Sistemde o an veri akışı sağlanan veya açık olan tüm haberleşme kanallarının listesini gösterir.
- ros2 topic echo <topic_adi>: Belirtilen topic üzerinden akan verileri anlık olarak terminal ekranında canlı izlemeni sağlar.
## Docker Komutları:
- 'docker ps': O an arka planda çalışmakta olan aktif konteynerleri listeler.
- 'docker images': Bilgisayarında yerel olarak indirilmiş/kayıtlı olan tüm Docker imajlarını listeler.
- 'docker stop <container_id_veya_adi>': Çalışmakta olan bir konteyneri güvenli bir şekilde durdurur.
