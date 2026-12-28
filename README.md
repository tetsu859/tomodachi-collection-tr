# Tomodachi Collection Türkçe Yama

Nintendo DS oyunu **Tomodachi Collection** (Japonya) için ticari olmayan, tam Türkçe hayran çevirisi.

**Sürüm:** v1.1, 23.12.2026

Bu depo **yalnızca yama dosyasını** içerir. Oyunun kendisi (ROM) yoktur ve paylaşılmaz. Yamayı kendi oyun kopyanıza uygulamanız gerekir.

| | |
|---|---|
| ![Tomodachi Collection: Türkçe meslek falı sonucu: Dansçı](img/ekran-1.webp) | ![Tomodachi Collection: Türkçe profil ayarları](img/ekran-2.webp) |
| ![Tomodachi Collection: Türkçe yemek dükkânı kataloğu](img/ekran-3.webp) | ![Tomodachi Collection: Ben Demir! Herkesle anında kaynaşırım!](img/ekran-4.webp) |

## Uyumlu sürüm

| | |
|---|---|
| Oyun | Tomodachi Collection (Japan) (Rev 1) |
| Oyun kodu | CCUJ, sürüm 1 |
| Dosya boyutu | 67.108.864 bayt (64 MB) |
| SHA-1 | `f37d5ff0e3444cf3fab38890efb71f4f14c96994` |

Yama **yalnızca bu sürümde** çalışır. Başka bir baskı (ilk baskı dahil) ya da önceden değiştirilmiş kopyalar farklı dosyalardır, yama bunlara uygulanamaz.

Yamalandıktan sonra çıkan dosyanın SHA-1 değeri: `6629800572aa028baa0e2db082ee25fb964c49ad`

## İndirme

[Releases](../../releases) sayfasından en son sürümü indirin ya da doğrudan [`patch/`](patch) klasöründeki `.xdelta` dosyasını alın.

## Nasıl uygulanır

### Tarayıcıdan (önerilen, program kurmadan)
1. https://tetsu859.com/tomodachi-collection/ adresini açın.
2. **Ayrıntılar** düğmesine basın (klavyede L).
3. **Tarayıcıda yamala** bölümünde **ROM'unu seç** ile kendi `Tomodachi Collection (Japan) (Rev 1).nds` dosyanızı seçin.
4. Site ROM'u tanır: doğru sürümse yamalar; yanlış sürümse, başka bir oyunsa ya da zaten Türkçe sürümse bunu söyler ve yamalamaz.
5. **Yamalı ROM'u indir** düğmesine basın; dosya `Tomodachi Collection (TR).nds` adıyla iner. Site çıkan dosyanın SHA-1 değerini de denetler.

ROM'unuz cihazınızdan çıkmaz: yama tarayıcının içinde uygulanır, hiçbir sunucuya gönderilmez. Chromium tabanlı tarayıcıda denendi; Safari ve Firefox'ta denenmedi. Telefonda büyük oyunlarda bellek yetmeyebilir; o zaman aşağıdaki araçlardan birini kullanın.

### Başka araçlarla
- **Windows:** [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) ile *Original file* olarak ROM'u, *XDelta patch* olarak yama dosyasını seçip **Apply patch**'e basın. Önce ROM'unuzun yedeğini alın.
- **Android:** UniPatcher uygulamasıyla ROM'u ve yama dosyasını seçip uygulayın.
- **Linux / macOS:** şu komutla:

```
xdelta3 -d -s "Tomodachi Collection (Japan) (Rev 1).nds" "Tomodachi Collection TR v1.1.xdelta" "Tomodachi Collection (TR).nds"
```

### v1.0'dan güncelleme
v1.0'ı kurduysanız küçük güncelleme yamasını o ROM'a uygulayabilirsiniz: `Tomodachi Collection TR v1.0 - v1.1 (güncelleme).xdelta`. Yalnız v1.0 Türkçe ROM'a uygulanır (SHA-1 `1d562f9c8cae95d5e24b009483ef30d5df16c592`). Emin değilseniz temiz ROM'a tam yamayı uygulayın.

## Neler çevrildi

- Mii konuşmaları, dertler, haberler, meslek falları, şarkı yazma kelimeleri, mini içerikler, menüler ve bütün ekran yazıları
- Yemek, kıyafet ve eşya adları
- Harita kartları, haber ve meslek resimleri, dükkân ve liste grafikleri, saat (ÖÖ/ÖS), para simgesi ¥
- Arkadaş Listesi'ndeki harf sekmeleri (A-B, C-D ... U-Z)
- Klavyeye ğ, Ğ, ı, İ, ş, Ş eklendi: Mii'lere ve adaya Türkçe ad verebilirsiniz
- Uzun kişilik adlarının sığması için ekran yerleşimi düzenlendi

Sesler Japonca kaldı. Mii'ler yazdığınız Latin harfli adları Japonca okunuşa yakın biçimde seslendirir.

## Nerede çalışır

| Ortam | Durum |
|---|---|
| melonDS | denendi |
| DeSmuME | denenmedi |
| Flaş kart | denenmedi |
| DSi | denenmedi |
| 3DS | denenmedi |

Tablo sitedeki Ayrıntılar penceresiyle aynıdır. "denenmedi" çalışmaz demek değil, bizim denemediğimiz demektir; denediyseniz [Issues](../../issues) bölümünden bildirin.

## Bilinen eksikler

- Şarkı sözlerinde ni, wa, no gibi ekler karaoke uyumu için Japonca okunuşla bırakıldı.
- Eşya ve kıyafetlerin 3B dokularındaki yazılar ve "OPEN!", "SALE" gibi orijinalde de İngilizce olan yazılar değiştirilmedi.
- Para tutarları oyun tarafından "9,300 ¥" biçiminde (virgülle) basılır.

## Test

melonDS ile test edildi: ilk açılış ve ada kurulumu, Mii oluşturma, haberler ve Mii Haber, Belediye, dükkânlar, meslek falı, şarkı yazma ve söyleme, oylama, Sıralama Panosu, Soru Salonu, Uyum Ölçer, Arkadaş Listesi.

Oyun içinde henüz görülmeyenler: dert çözme, Dome konseri, iş haberi ve mini içerikler. Gerçek konsolda (flaş kart), DSi'de, 3DS'te ve kablosuz iletişimde denenmedi. Bu sahnelerden gelen bildirimler özellikle değerli.

## Kayıt dosyası

Japonca sürümde başladığınız adaya devam edebilirsiniz. `.sav` dosyasının adını yamalı ROM'un adıyla aynı yapın (ör. `Tomodachi Collection (TR).sav`).

Emülatör kayıt anları (save state) kullanmayın; oyun yalnız Belediye'de kaydeder.

**Güncelleme:** Yeni sürümün tam yaması yine **temiz (orijinal) ROM'a** uygulanır, eski Türkçe ROM'a değil. Adında "güncelleme" olan küçük bir yama çıkarsa o yalnız bir önceki Türkçe sürüme uygulanır. Yamalayıcı hata verdiyse çıkan dosyayı silin, kullanmayın: hata verse bile yarım, bozuk bir dosya bırakabilir. Doğru sonucun SHA-1 değeri [Uyumlu sürüm](#uyumlu-sürüm) bölümünde ve `OKUBENI.txt` dosyasında yazar. Güncellemeden önce oyunun içinden kaydedin; yeni ROM'a eskisinin adını verin ya da `.sav` dosyasının adını yeni ROM'un adına çevirin.

## Hata bildirimi

Yazım hatası, taşan ya da kesilen satır, Japonca kalan bir yer ya da donma görürseniz [Issues](../../issues) bölümüne ekran görüntüsüyle ve oyunun hangi ekranında olduğunu belirterek yazın.

Bildirim formu yama sürümünü, nerede oynadığınızı (emülatör ya da konsol), oyunun neresinde olduğunu ve ne gördüğünüzü sorar.

## Sürüm notları

- **v1.1** (23.12.2026): Arkadaş Listesi harf sekmeleri Türkçe
- **v1.0** (10.12.2026): ilk sürüm

Ayrıntılar [SURUM_NOTLARI.md](SURUM_NOTLARI.md) dosyasında.

## Yasal not

Bu ticari olmayan bir hayran çevirisidir. Tomodachi Collection Nintendo'ya aittir. Bu depo oyun verisi içermez. Yama ve yamalı ROM satılamaz.

## Öbür çeviriler

Bütün yamalar, ekran görüntüleri ve tarayıcıda yamalama: **[https://tetsu859.com/](https://tetsu859.com/)**

| Oyun | Sürüm | Depo |
|---|---|---|
| Trace Memory | v1.0 | [trace-memory-tr](https://github.com/tetsu859/trace-memory-tr) |
| Professor Layton and the Curious Village | v1.1 | [professor-layton-tr](https://github.com/tetsu859/professor-layton-tr) |
| Tomodachi Collection | v1.1 | [tomodachi-collection-tr](https://github.com/tetsu859/tomodachi-collection-tr) |
| Hotel Dusk: Room 215 | v1.0 | [hotel-dusk-tr](https://github.com/tetsu859/hotel-dusk-tr) |
| Chrono Trigger | v1.0 | [chrono-trigger-tr](https://github.com/tetsu859/chrono-trigger-tr) |
| Pokémon Black | v1.0 | [pokemon-black-tr](https://github.com/tetsu859/pokemon-black-tr) |
| Phoenix Wright: Ace Attorney | v1.0 | [ace-attorney-tr](https://github.com/tetsu859/ace-attorney-tr) |
| Inazuma Eleven | v1.0.1 | [inazuma-eleven-tr](https://github.com/tetsu859/inazuma-eleven-tr) |
| The World Ends With You | v1.0 | [the-world-ends-with-you-tr](https://github.com/tetsu859/the-world-ends-with-you-tr) |
