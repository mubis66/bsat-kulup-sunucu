# BSAT Kulüp Sunucusu

**Ad:** Müberra Reyhan Elif Yazıcı
**Port:** 8021

## Adımlar

- **Adım 1:** free, df, nproc ve ip komutlarıyla makinenin belleğine, diskine, çekirdek sayısına ve IP adresine baktım.
- **Adım 2:** kulup grubunu ve /srv/kulup klasörünü oluşturdum, sahip ve grup izinlerini 775 olarak ayarladım.
- **Adım 3:** Nginx'i kurdum, 8021 portunda /srv/kulup klasörünü yayınlayacak şekilde ayarladım ve açılışta başlamasını sağladım.
- **Adım 4:** duyurular.txt'den sayfa üreten duyuru.sh betiğini yazdım ve cron ile 5 dakikada bir çalışacak şekilde ayarladım.
- **Adım 5:** ss ve curl ile 8021 portunun dinlendiğini ve 200 OK yanıtı verdiğini doğruladım.
- **Adım 6:** journalctl ve Nginx erişim günlüğünün son satırlarını kaydettim.
- **Adım 7:** /srv/kulup klasörünü tar ile tarihli bir arşive yedekledim ve içeriğini listeledim.

## Yapay zekâ kullanımı

Komutları adım adım öğrenmek ve hata aldığımda (sudo şifresi, nano düzenlemesi, cron) çözmek için Claude'dan yardım aldım. Çıktıları kendim okudum.
