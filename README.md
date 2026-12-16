# Bilişim Kulübü Sunucusu

## Öğrenci Bilgileri
- Ad: Mehmet Emin Karaer
- Port: 8063

## Yapılan Çalışmalar

### Adım 1 - Makineyi Tanıma
Bellek, disk, işlemci çekirdeği ve ağ bilgileri incelendi.

### Adım 2 - Kulüp Klasörü
kulup grubu oluşturuldu. /srv/kulup klasörü ve izinleri ayarlandı.

### Adım 3 - Web Sunucusu
Nginx kuruldu, 8063 portunda çalışacak şekilde yapılandırıldı.

### Adım 4 - Duyuru Betiği
Duyuru betiği oluşturuldu ve cron ile 5 dakikada bir çalışacak şekilde ayarlandı.

### Adım 5 - Ağ Kontrolü
Sunucunun portu dinlediği ve HTTP 200 yanıtı verdiği kontrol edildi.

### Adım 6 - Günlükler
Nginx servis ve erişim günlükleri incelendi.

### Adım 7 - Yedekleme
/srv/kulup klasörü tarihli tar.gz arşivi olarak yedeklendi.

## Yapay Zeka Kullanımı
ChatGPT, Linux komutlarını anlamak, hata mesajlarını yorumlamak ve
yapılandırma işlemlerinde rehberlik almak amacıyla kullanıldı.

