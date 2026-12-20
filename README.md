# Bilişim Kulübü Sunucusu

Ad: Kerim Özcan
Port: 8042

## Adımlar
- Adım 1: free, df, nproc ve ip komutlarıyla makinenin belleğine, diskine, çekirdek sayısına ve IP adresine baktım.
- Adım 2: kulup grubunu ve /srv/kulup klasörünü oluşturdum, sahip/grup ve izinleri (775) ayarladım.
- Adım 3: Nginx'i kurdum, portu 8042 ve kök klasörü /srv/kulup yaptım, açılışta başlaması için enable ettim.
- Adım 4: duyurular.txt'den sayfa üreten duyuru.sh betiğini yazdım ve cron ile her 5 dakikada bir çalışacak şekilde ayarladım.
- Adım 5: ss ile 8042 portunun dinlendiğini, curl -I ile 200 OK döndüğünü gördüm, sayfayı tarayıcıda açtım.
- Adım 6: journalctl ile nginx servis günlüğüne, access.log ile erişim kayıtlarına baktım.
- Adım 7: /srv/kulup klasörünü tarihli tar.gz arşivine yedekledim ve içini listeledim.

## Yapay zekâ kullanımı
Komutların ne işe yaradığını öğrenmek ve takıldığım yerlerde (WSL kurulumu, şifre, nano) hata ayıklamak için Claude kullandım.
