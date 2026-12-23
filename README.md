# İndirim Listeleri

NVDA ekran okuyucusu için Türkçe market indirim listeleri eklentisi.

## İndir ve kur

[En güncel kararlı sürümü indir](https://github.com/turgay10/indirim-listeleri/releases/latest)

İlk yayımlanan sürüm: [indirimListeleri_0.3.4.nvda-addon](https://github.com/turgay10/indirim-listeleri/releases/download/v0.3.4/indirimListeleri_0.3.4.nvda-addon).

İndirilen paketi NVDA ile açın, standart kurulum ve yeniden başlatma sorularını onaylayın. Ctrl+NVDA+I, İndirim Listeleri penceresini açar.

## Eklenti güncellemeleri

NVDA açılışı tamamlandıktan yaklaşık 30 saniye sonra ve ardından saatte bir GitHub'daki yeni kararlı sürüm denetlenir. 0.3.9 ve sonrasında geçici denetim hatalarında birer dakika arayla en fazla üç kısa tekrar yapılır. Başka bir iletişim kutusu açıksa güncelleme sorusu ertelenir; tanılama kayıtları NVDA günlüğüne yazılır. 0.3.11 ve sonrasında her sorgu taze GitHub sürüm bilgisi ister; ilk otomatik denetimde yeni sürüm bulunmazsa 45 saniye sonra bir kez daha kontrol edilir. Otomatik denetimi NVDA > Tercihler > Ayarlar > İndirim Listeleri bölümünden açıp kapatabilirsiniz.

0.3.7 ve sonrasında otomatik denetim yeni sürüm bulduğunda **Evet/Hayır** iletişim kutusu açılır. Evet ile paket indirilir ve NVDA'nın standart kurulum penceresi açılır. Hayır ile eski sürüm değişmeden devam eder; aynı NVDA oturumunda aynı sürüm tekrar otomatik sorulmaz. Aynı bölümdeki **Eklenti güncellemesini şimdi denetle** komutuyla istediğiniz zaman elle kontrol yapabilirsiniz. F5 ise market verilerini yeniler; eklenti sürümünü güncellemez.

## Yeni sürüm yayımlama (proje sahibi)

Yeni NVDA eklenti paketini `packages/indirimListeleri_X.Y.Z.nvda-addon` adıyla depoya ekleyin. `manifest.ini` içindeki eklenti kimliği ve sürüm numarası dosya adıyla uyumlu olmalıdır. GitHub Actions'daki **NVDA eklentisini yayımla** iş akışını ilgili sürüm numarasıyla manuel çalıştırın. İş akışı paketi doğrular ve kararlı Release'e yükler; var olan dosyanın üzerine yazmaz.

Eski sürümü değiştirmek yerine yeni ve artan bir sürüm numarası kullanın.

## Uyumluluk

Paket manifestine göre NVDA 2024.1 ve sonrası gereklidir; son test edilen sürüm 2026.1 olarak belirtilmiştir.
