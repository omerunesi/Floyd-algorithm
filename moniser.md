Sprint 2 — Telemetri omurgası (tamamlandı, 20/20 görev)

Telemetri hattının merkezi kuruldu:

Toplama ve saklama: OTel Collector tabanlı kendi collector imajımız ve merkezi gateway kuruldu. Veriler ClickHouse'ta tutuluyor; şemayı Moniser sürümlü olarak yönetiyor. HyperDX isteğe bağlı bileşen.
Config üretimi: Gateway ve ajan config'leri katalogdan otomatik üretiliyor. Config'ler sürümleniyor ve iki sürüm arasındaki fark görülebiliyor.
Ajan yönetimi: Ajanlar kaydediliyor. Token bir kez gösteriliyor; iptal ve yenileme yapılabiliyor. Güncel olmayan config'le çalışan ajan tespit ediliyor.
Saklama: Saklama süresi ortam, sinyal ve servis bazında arayüzden ayarlanıyor. İsteğe bağlı olarak mevcut veriye de uygulanabiliyor.
Gizlilik: Hazır ve özel maskeleme kuralları var. LLM içeriği varsayılan olarak toplanmıyor; açmak gerekçe istiyor. Kullanıcı kimlikleri takma ada çevriliyor.
Sorgu ve izleme:
Telemetri sorguları yetkiye göre süzülüyor; kullanıcı yalnızca yetkili olduğu ortamın verisini görüyor.
Hat sağlığı ekranında ajanların son görülme zamanı, reddedilen/düşen kayıtlar, kuyruk doluluğu ve veri hacmi izleniyor.
Ekranlar: telemetri arka uçları, ajanlar, config görüntüleyici, telemetri ayarları (saklama, maskeleme, boyut profili).
Kurulum ve işletim:
Docker Compose telemetri profili ve internet erişimi olmayan ortamlar için çevrimdışı kurulum paketi (v1).
Moniser kendi telemetrisini de aynı hatta gönderiyor.
Güvenlik iyileştirmeleri: CLI işlemleri audit'e yazılıyor; şifrelenmiş (base64, URL kodlu) sırlar da loglarda maskeleniyor; ortam bazında izinli adres listesi (SSRF koruması) eklendi; arayüz parça parça yükleniyor.

Sprint 3 — Worker, keşif ve canlı durum (başladı, 1/20 görev)

Hedef: Moniser'in arka planda kendi kendine çalışması ve ekranların canlı olması.

Worker ve zamanlama:
Arka plan iş süreci kuruluyor.
Servisler katalogdaki aralıklarla otomatik kontrol edilecek.
Birden çok kopya çalışsa da her iş bir kez çalışacak.
Ağ bölgeleri:
Ayrı ağdaki ortamlar o bölgedeki worker'larla kontrol edilecek.
Bölge worker'ları yalnızca Redis'e ve Moniser API'sine erişecek; ana şifreleme anahtarı merkezde kalacak.
Kontrol sonuçları:
Son durum anlık olarak tutulacak.
Uzun dönem geçmiş, diğer telemetriyle aynı hattan ClickHouse'a yazılacak.
Keşif ve sürüm tespiti:
Keşfedilen kaynaklar kataloğa otomatik işlenecek; elle girilen bilgiler ezilmeyecek, kaybolan kayıtlar silinmeyip işaretlenecek.
Uygulama sürümleri ve özellikleri otomatik tespit edilecek.
Canlı arayüz: Durum değişiklikleri sayfa yenilenmeden ekrana gelecek. Genel bakış (ana sayfa) ve envanter ekranları canlı olacak.
Yeni kontroller: TLS sertifika bitişi ve zincir doğrulaması, TCP port, DNS.
Bakım ve işletim: Audit, token ve kontrol geçmişi budaması; katalog sözlüğünün düzenli senkronu ve gateway sağlık yoklaması; gateway config'i güncel değilse kalıcı uyarı; saklama değişikliklerinin arka planda takibi.
Tamamlanan (M3-14): Loglarda URL içindeki kullanıcı:şifre ve sorgu değerleri artık maskeleniyor.
