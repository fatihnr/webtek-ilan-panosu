# Staj ve İş İlanı Panosu (ISE-201 Dönem Ödevi)

- Ad Soyad: Fatih Anar
- Canlı Site (GitHub Pages): https://fatihnr.github.io/webtek-ilan-panosu/

## Adımlar

- **Adım 0 — Depo ve Yayın:** GitHub'da herkese açık `webtek-ilan-panosu` deposunu açtım, bilgisayarıma klonladım, ilk `index.html` dosyasını gönderip GitHub Pages yayınını etkinleştirdim.
- **Adım 1 — Anlamsal İskelet:** `header`, `nav`, `main`, iki `section` ve `footer` öğeleriyle anlamsal HTML5 yapısını, `#durum` ve `#ilanlar` alanlarıyla birlikte kurdum.
- **Adım 2 — Başvuru Formu:** `#basvuru` formunu zorunlu alanlar, telefon için `05` ile başlayan 11 haneli `pattern` doğrulaması ve URL kontrolüyle oluşturdum; `form.js` ile sayfa yenilenmeden bildirim gösterip formu sıfırladım.
- **Adım 3 — Tema:** `stil.css` dosyasında `:root` altında kişisel `--ton: 57` değişkenini ve ondan türeyen `--ana` rengini tanımlayıp tüm sayfayı bu temayla biçimlendirdim.
- **Adım 4 — Duyarlı İlan Izgarası:** `#ilanlar` listesini CSS Grid (`repeat(auto-fit, minmax(...))`) ile dar ekranda tek sütun, geniş ekranda çok sütunlu olacak şekilde düzenledim.
- **Adım 5 — Veriden İlan Üretme:** `ilanlar.json` dosyasına 9 ve 10 numaralı iki hayali ilan ekledim, `app.js` içindeki `fetch` hata kontrolü ve JSON okuma adımlarını tamamlayıp ilanları kart olarak ekrana bastım.
- **Adım 6 — Süzgeç ve Arama:** `#alan` seçim kutusu ve `#arama` metin kutusunu ekleyip pozisyon ve firma adına göre büyük/küçük harf duyarsız, birlikte çalışan süzme mantığını yazdım.
- **Adım 7 — Başvuracaklarım:** Her karta `.basvur` düğmesi ve başlık yanına `#liste-sayisi` sayacı ekledim; `#ilanlar` üzerinde olay delegasyonu ile seçimleri `localStorage`'da `basvuracaklarim` anahtarıyla kalıcı sakladım.
- **Adım 8 — ES Modülleri:** Veri getirme işlevini `veri.js` dosyasına `export` ile taşıdım, `app.js` içinde `./veri.js` yolundan `import` edip `index.html`'de betiği `type="module"` olarak bağladım.

## Yapay Zekâ Kullanımı

Bu ödevde Gemini'dan yararlandım. Ödev adımlarını planladım ve her adımı kontrol ettirip doğrulattım.
