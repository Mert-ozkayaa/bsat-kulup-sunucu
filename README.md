# Bilişim Kulübü Web Sunucusu

- **Ad Soyad:** Mert Özkaya
- **Port:** 8055

## Adımlarda Neler Yaptım?

- **Adım 1 (Makineyi Tanıma):** `free`, `df`, `nproc` ve `ip` komutlarıyla WSL Ubuntu ortamının RAM, disk doluluğu, çekirdek sayısı ve IP adresini kontrol edip `1-makine.txt` dosyasına kaydettim.
- **Adım 2 (Kulüp Klasörü):** `kulup` grubunu oluşturup kendi kullanıcımı bu gruba ekledim, `/srv/kulup` klasörünü açıp sahiplik ve `775` izinlerini ayarladım.
- **Adım 3 (Web Sunucusu):** Nginx'i kurdum, yapılandırma dosyasını `8055` portu ve `/srv/kulup` dizini için düzenleyip `nginx -t` ile test ettikten sonra servisi yeniden başlatıp etkinleştirdim.
- **Adım 4 (Duyuru Betiği ve Cron):** `duyurular.txt` dosyasından HTML sayfası üreten `duyuru.sh` betiğindeki satır sayısı ve tarih kısımlarını tamamlayıp çalıştırma izni verdim; `crontab` ile her 5 dakikada bir çalışacak şekilde ayarlayıp otomatik güncellendiğini gördüm.
- **Adım 5 (Ağdan Kontrol):** `ss` ile `8055` portunun dinlendiğini, `curl -I` ve tarayıcıyla sayfanın `200 OK` döndüğünü doğruladım.
- **Adım 6 (Günlükler):** `journalctl` ile Nginx servis günlüğünün, `tail` ile erişim günlüğünün son 5 satırını inceleyip kaydettim.
- **Adım 7 (Yedekleme):** `/srv/kulup` klasörünü `tar` ile günün tarihini taşıyan sıkıştırılmış arşive yedekleyip içeriğini listeledim.

## Yapay Zekâ Kullanımı

WSL Ubuntu ve GitHub SSH kurulumunda, komutların sözdizimini doğrulamada ve `duyuru.sh` betiğindeki satır sayma ile tarih komutlarını kontrol etmede yapay zekâdan yararlandım. Tüm komutları kendi ortamımda çalıştırıp çıktıları inceledim.
