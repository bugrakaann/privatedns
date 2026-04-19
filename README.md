# Stealth & Fail-Safe DNS Resolver 🛡️

Bu proje, DPI (Deep Packet Inspection), IP bazlı / SNI bazlı engellemeleri bypass etmek ve en hızlı şekilde DNS çözümlemek için **Docker**, **Nginx**, **AdGuard Home** ve **Unbound** kullanarak geliştirilmiş **Stealth (Kamuflajlı)** bir DNS Server çözümüdür.

## 🔥 Mimarinin Özellikleri
- **Kamuflaj Katmanı (Nginx):** Nginx, 443 portunda standart, masum görünümlü bir web sayfası (JSON api dönüşü) sunar. ISP'ler DNS sorgu paketlerinizi değil sıradan bir API trafiğini ('/v1/check-update') görür.
- **Yönetim Katmanı (AdGuard Home):** AdGuard Home, paralel bir şekilde aynı anda sizin seçtiğiniz en hızlı DoH (DNS-over-HTTPS) hizmetlerine ve kendi Unbound sunucunuza sorguyu atar. Kim önce dönerse (Torrent mantığı) onu sağlar. Reklam engelleyicisi aktiftir.
- **Bağımsızlık Katmanı (Unbound):** Harici tüm DoH DNS'leri yasaklansa/engellense de `stealth-unbound` DNS sunucusu doğrudan root server'lara sorarak sansürsüz bir DNS çözümü sağlar. Yüksek önbellek ayarları sebebiyle hızlıdır.
- **Fail-Safe:** AdGuard Home iç ayarlarına Parallel Request tanımlandığı sürece tek nokta hata kaynağı oluşmaz. Dış DNS sunucularında veya root serverda sorun varsa diğeri cevap verecektir.
  
---

## 🛠️ Kurulum Adımları (Ubuntu VPS)

### 1. Kurulum Öncesi Hazırlıklar
Sunucunuza Docker ve Docker Compose'u kurun, kendi domainize ait SSL sertifikanızı temin edin. Nginx SSL sertifikası sağlamak için Certbot (Let's encrypt) öneriyoruz:

```bash
sudo apt update
sudo apt install docker.io docker-compose certbot
```

> **Önemli:** Ubuntu sunucunuza (Örn: api.bugrakaan.dev) bir domain ve A kaydı tahsis ettiğinizi varsayıyoruz!

SSL Sertifikası oluşturma:
```bash
sudo certbot certonly --standalone -d api.bugrakaan.dev
```
> Çıkan `/etc/letsencrypt/live/api.bugrakaan.dev/` dizinindeki `fullchain.pem` ve `privkey.pem` dosyalarını bu projedeki `nginx/certs/` içerisine kopyalayınız.

### 2. Projenin Ayağa Kaldırılması
Projenizin ana dizinine giderek Docker konteynerlerini başlatın: (İlk başlatmada biraz uzun sürebilir)

```bash
docker-compose up -d
```

### 3. AdGuard Home'un Yapılandırılması (Çok Önemli!)
Tarayıcınız ile sunucunuzun 3000 portuna bağlanın, DNS kurulum ekranı gelecektir.
- **Web Arayüzü**: `Listen Interface: All Interfaces`, Port: `80` olarak seçin. Devam deyin (Kullanıcı adı şifre belirleyin).  
- *Uyarı: Portun kesinlikle `80` olduğundan (8080 veya farklı bir port olmadığından) emin olun çünkü Nginx 80 (Docker içerisinden 10.0.0.10:80) portundan erişime çalışacaktır.*  

**DNS Sunucuları ve Paralel Sorgu Ayarı:**  
AdGuard arayüzüne (8080 portu üzerinden `http://<sunucu-ipadresi>:8080/`) giriş yapın:
1. `Settings (Ayarlar)` -> `DNS Settings (DNS Ayarları)`
2. Yukarıdaki *Upstream DNS Servers* alanına şunları girin:
    ```text
    10.0.0.11:53 
    https://dns.cloudflare.com/dns-query
    ```
    *(10.0.0.11:53 sizin kendi bağımsız Unbound sunucunuzdur. İstediğiniz DoH servislerini de buraya ekleyebilirsiniz.)*
3. Aynı sayfada altında bulunan **"Parallel requests (Paralel Sorgu)"** tuşunu işaretleyin!
4. **Uygula (Apply)** butonuna tıklayın.

**DoH'ı Unencrypted olarak kabul etmek:**  
Nginx halihazırda şifreli olan HTTPS trafiğini çözüyor ve AdGuard'a şifresiz olarak aktarıyor, böylelikle ekstra performans kayıplarının önüne geçiliyor. Bunu desteklemek için:
Sunucunuzda `adguard/work/AdGuardHome.yaml` dosyasını bir text editörle açın.
`allow_unencrypted_doh:` satırını bulun ve `false` yerine `true` yapın. Eğer yoksa `dns:` altına ekleyin:
```yaml
dns:
  ...
  allow_unencrypted_doh: true
  ...
```
Ve `docker-compose restart adguard` yazarak AdGuard'ı yeniden başlatın.

---

## 📱 Cihazlarda Kullanım

Kendi `api.bugrakaan.dev` (veya `siteadi.com`) alan adınızı nginx configine ve iOS Profil dosyasına girdikten sonra her şey hazırdır!

- **iPhone / iPad:** `/mobileconfig/stealth-dns.mobileconfig` dosyasını telefonunuza Airdrop ya da E-Posta ile yollayın. Üstüne basarak "Profili Yükle" diyin. Telefonunuzda Ayarlar uygulamasından profili doğrulayın. (VPN & Cihaz Yönetimi -> DNS alanından otomatik/aktife geçtiğine emin olun)
- **Windows / Mac (Tarayıcı Üstü):** Chrome, Brave veya Firefox ayarlarına girerek **Özel DNS (Secure DNS)** adımına gidin. Custom/Özel URL adresini seçin ve şunu girin: 
`https://api.bugrakaan.dev/v1/check-update`

Artık internetteki bütün DNS istekleriniz standart bir 443 web paketi görünümünde ve DPI Bypasslı şekilde sunucunuza iletiliyor!
