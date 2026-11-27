# Sabah Bülteni

Kişisel izleme listesi ve kaynak bağlantılı son 24 saat haber arşivi.

## Kullanım
Dashboard: http://localhost:5173/. Listeye eklenen ve kaldırılan kayıtlar kalıcı veritabanında saklanır. Şimdi tara, Google Haberler başlıklarını toplar; kaynak tarihi ve erişim uyarıları birlikte arşivlenir. Manuel tarama editoryal doğrulama içermez.

## Sabah görevi
Her gün Europe/Istanbul 09:00'da başlayan Codex görevi ETKİN. Gönderen goodmorningnewsss@gmail.com, alıcı ismail.kirkil@katmerciler.com.tr. Gmail profil adresi doğrulandı ve bağlantı testi SENT teyidi aldı. Bu teyit alıcı sunucusunda teslim edildiği anlamına gelmez. Bilgisayar ve Codex açık olmalıdır. Araştırma süresi nedeniyle gönderim 09:00'dan sonra gerçekleşebilir.

Görev güncel listeyi scripts/bulletin-client.mjs read ile okur, kaynakları araştırır, Türkçe bülteni scripts/bulletin-client.mjs save ile arşivler ve Gmail bağlantısıyla gönderir. Yerel istemcinin okuma, kayıt ve kayıt sonrası doğrulaması test edildi. Tarih tabanlı bülten kimliği ve Gmail gönderilmiş ileti kontrolü mükerrer gönderimi önlemeye yöneliktir. İlk zamanlanmış çalışmanın tamamlanması henüz gözlenmedi.

## Yayımlama

## Yerel arşiv dayanıklılığı (25 Kasım 2026)

`node scripts/bulletin-client.mjs read` önce `http://127.0.0.1:5173` API'sini kullanır. Bağlantı hatasında mevcut dashboard SQLite veritabanına geçer; yeni/boş veritabanı veya varsayılan liste oluşturmaz. `--local` doğrudan aynı kalıcı kaydı kullanır. Birden fazla uygun veritabanı bulunursa seçim yapmadan hata verir.

`node scripts/bulletin-client.mjs save <JSON>` aynı yedek yolu destekler. Şema ve son 24 saat kontrolleri korunur; işlem içinde kayıt, aynı kimlikte güncelleme ve bağımsız yeniden okuma yapılır. `saved:true`, `verified:true`, `storage:dashboard-sqlite` başarılı yerel arşiv kaydıdır. Bu sonuç sitenin internette yayımlandığı anlamına gelmez. Eski outputs dosyaları otomatik içe aktarılmaz ve e-posta yeniden gönderilmez.

Doğrulama: `node --test scripts/local-dashboard.test.mjs`. Test ayrı geçici veritabanında çalışır, kullanıcı arşivine örnek bülten eklemez.

Çalışma oturumunun dosya yazma ve ağ erişimi gerekir. Oturum kapsamlı izin sonraki zamanlanmış çalışmada garanti değildir; istemci bu izinleri değiştirmez. `EACCES` erişim kısıtı, `ECONNREFUSED`/`ETIMEDOUT` bağlantı sorunudur. Geliştirme sunucusu ve istemci IPv4 loopback adresine sabitlenmiştir; sunucu için port değişimine izin verilmez.
Özel site henüz canlı değil; önceki yayımlama proje sürüm klasöründeki ortam yazma engeline takıldı. Çalışan sistem yerel dashboard ve Codex Gmail bağlantısından oluşur. WebMCP araçları ayrıca mevcut ancak bu ortamda doğrulanmadı; etkin sabah görevi bu araçlara bağımlı değildir.
