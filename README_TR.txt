VORTEX SANAL ISLEM LABORATUVARI v0.4

KURULUM
1. ZIP dosyasini cikartin.
2. index.html, manifest.webmanifest, sw.js ve README_TR.txt dosyalarini GitHub Pages deposunun kok dizinine yukleyin.
3. Mevcut dosyalarin uzerine yazin.
4. GitHub Pages dagitiminin tamamlanmasini bekleyin.
5. Sayfayi acin. Eski PWA onbellegi kalirsa sayfayi sert yenileyin veya tarayici site verisini temizleyip yeniden acin.

FORMATION SECIMI
- Once grafik verisini yukleyin.
- "Grafikte mum alani sec" dugmesine basin.
- Mumlarin uzerinden yatay/dikey bir kare surukleyin.
- Kare icindeki kapanmis mumlarin tamami, mum sirasi korunarak kaydedilir.
- Tek mum secimi de kabul edilir; iki mum zorunlulugu yoktur.
- Ozellikler: mum govdesi, ust/alt fitil, yon, goreli hacim ve mum bazli fiyat degisimi.
- Kaydedilen oruntu, ayni mum sayisina sahip gecmis pencerelerle karsilastirilir.

20 COIN OTOMATIK TAKIP
- Binance USDⓈ-M seciliyken uygulama acilisinda 20 coin icin secili zaman diliminin son 7 gunluk kapanmis mum verisini yukler.
- Ardindan 20 coin icin birlestirilmis Binance WebSocket kline akisina baglanir.
- Her kapanan mumda fiyat/veri ve kayitli formation benzerligi guncellenir.
- Son 7 gunluk pencere surekli kayan pencere olarak tutulur; 7 gunde bir tam gecmis veri yenilemesi yapilir.
- Zaman dilimi degistirilirse takip yeni zaman dilimi icin yeniden baslatilir.
- Bu takip yalnizca uygulama sayfasi acik ve internet baglantisi varken calisir. Tarayici kapaliyken veya telefon uygulamayi uykuya aldiginda arka planda kesintisiz calisma garantisi yoktur.
- Otomatik takip bu surumde Binance USDⓈ-M WebSocket kullanir. OKX gecmis veri kaynagi olarak kalir.

ONEMLI SINIRLAR
- Gercek emir gonderilmez. Tum islemler sanaldir.
- Formation eslesmesi istatistiksel karlilik kaniti degildir; kayitli oruntuye gore benzerlik aramasidir.
- Bu surumde makine ogrenmesi modeli egitilmez.
- LIQ fiyati genel bir yaklasimdir; borsanin gercek tasfiye hesaplamasi degildir.
- Spread, kayma ve komisyon varsayimlari kullanici tarafindan belirlenir.
- Binance API veya WebSocket erisimi bolgesel ag kisitlari, CORS, servis kesintisi veya baglanti sorunlari nedeniyle calismayabilir. Gercek cihaz ve borsa baglantisi kullanici tarafinda test edilmelidir.
- Telefon tarayicisi uygulamayi arka plana aldiginda WebSocket baglantisini durdurabilir. Gercek 7/24 izleme icin daha sonra sunucu tabanli bir servis gerekir.

VERI VE GIZLILIK
- Islem/formation kayitlari tarayicinin localStorage alaninda saklanir.
- Borsa API anahtari istenmez; yalnizca herkese acik piyasa verileri kullanilir.
- Tarayici verileri silinirse yerel kayitlar kaybolabilir. Onemli CSV ciktisini disari aktarip saklayin.
