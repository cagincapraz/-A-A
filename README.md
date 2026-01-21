🌍 Geo-Memory: Mekansal Hafıza Platformu (Web GIS)
"Anılarınızı sadece zamana değil, mekana da sabitleyin."

Bu proje, kullanıcıların kişisel anılarını (fotoğraf ve hikaye) harita üzerinde belirli koordinatlara sabitlemesini, kategorize etmesini ve filtrelemesini sağlayan etkileşimli bir Web GIS (Coğrafi Bilgi Sistemi) uygulamasıdır.
🚀 Proje Hakkında
Geo-Memory, modern web teknolojileri kullanılarak geliştirilmiş, istemci-sunucu (Client-Server) mimarisine sahip bir harita uygulamasıdır. Kullanıcılar, dünya üzerindeki herhangi bir noktaya tıklayarak o konumla ilişkili bir fotoğraf ve açıklama ekleyebilirler.

🌟 Temel Özellikler
🗺️ İnteraktif Harita: Leaflet.js altyapısı ile dinamik harita kontrolü.

📷 Fotoğraf Yükleme: Kullanıcıların yerel cihazlarından (.jpg, .png) fotoğraf yükleyebilmesi (Multer entegrasyonu).

🔐 Kimlik Doğrulama (Auth):

Kayıt & Giriş: Güvenli kullanıcı yönetimi.

Rol Tabanlı Erişim (RBAC): Admin (Silme yetkisi) ve Editor (Ekleme yetkisi) ayrımı.

📂 Veri Yönetimi: JSON tabanlı NoSQL yapı ile taşınabilir veri tabanı (Database Portability).

🌍 WMS & WFS Entegrasyonu:

WMS: Terrestris sunucularından topoğrafik harita altlığı.

WFS (Simüle): RESTful API üzerinden GeoJSON formatında vektör veri servisi.

🔍 Filtreleme & Arama: Kategoriye göre (Doğa, Şehir, Yemek) filtreleme ve şehir arama özelliği.

⚡ Yüksek Performans: Node.js backend ile asenkron ve hızlı veri işleme.
Alan,Teknoloji,Açıklama
Frontend,"HTML5, CSS3, JavaScript",Arayüz ve kullanıcı etkileşimi
Map Library,Leaflet.js,Harita motoru ve katman yönetimi
Backend,Node.js,Sunucu taraflı çalışma ortamı
Framework,Express.js,API yönetimi ve yönlendirme (Routing)
File Upload,Multer,Dosya yükleme ve depolama yönetimi
Database,JSON (File System),Hafif ve kurulum gerektirmeyen veri yapısı
Tunneling,Ngrok,Yerel sunucuyu (Localhost) dış dünyaya açma
⚙️ Kurulum ve Çalıştırma
Projeyi kendi bilgisayarınızda çalıştırmak için aşağıdaki adımları izleyin.

1. Ön Hazırlık
Bilgisayarınızda Node.js yüklü olmalıdır.

2. Projeyi İndirin ve Bağımlılıkları Yükleyin
Terminali açın ve proje klasörüne gidip şu komutu çalıştırın:Bash

npm install
(Bu komut express, cors, multer gibi gerekli paketleri yükleyecektir.)

3. Sunucuyu Başlatın
Aşağıdaki komut ile Backend sunucusunu ayağa kaldırın:

Bash

node server.js
Terminalde şu çıktıyı görmelisiniz:

🌍 SİSTEM HAZIR! (JSON Veritabanı + Auth + Upload) 🚀 Sunucu Hazır: http://localhost:3000
4. Tarayıcıda Açın
Tarayıcınızın adres çubuğuna şunu yazın: http://localhost:3000

📡 API Dokümantasyonu (Endpoints)
Proje, istemci ile haberleşmek için aşağıdaki REST API uç noktalarını kullanır:

Kullanıcı İşlemleri
POST /api/register -> Yeni kullanıcı kaydı oluşturur.

POST /api/login -> Kullanıcı girişi yapar ve rol bilgisini döner.

Veri İşlemleri (WFS - GeoJSON)
GET /api/photos -> Tüm harita verilerini (koordinat, resim, açıklama) getirir.

POST /api/photos -> Yeni bir konum ve fotoğraf verisi kaydeder.

DELETE /api/photos/:id -> Belirtilen ID'ye sahip veriyi siler (Sadece Admin).
Performans Testi
Sunucunun yük altındaki kararlılığını ölçmek için özel bir Node.js scripti ile stres testi uygulanmıştır.

Araç: Custom Node.js Load Tester

Senaryo: 20 Eşzamanlı Kullanıcı (Concurrency)

Sonuç: Ortalama 16ms gecikme ile 2000 RPS (Saniyedeki İstek Sayısı) başarıyla karşılanmıştır.

👥 Katkıda Bulunanlar
[ÇAĞIN ÇAPRAZ] - Lead Developer & GIS Analyst

📝 Lisans
Bu proje eğitim amaçlı geliştirilmiştir ve açık kaynaklıdır.
