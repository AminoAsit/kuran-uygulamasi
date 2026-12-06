# Kur'an-ı Kerim: Meal ve Dinle

iOS uygulamasının gizlilik politikası ve destek sayfası: https://aminoasit.github.io/kuran-uygulamasi/

## Uygulama içi duyurular

`duyuru.json` uygulama her açıldığında (internet varsa) okunur. Kullanıcının daha önce görmediği ilk duyuru bir kez gösterilir. Yeni duyuru için listenin başına yeni `id` ile bir kayıt eklemek yeter; uygulamayı güncellemek gerekmez. Alanlar: `id`, `baslik`, `metin`, `adimlar`, `gorsel` (+ `gorselOran` = genişlik/yükseklik), `dugme`, `link` (`/kible` gibi uygulama içi rota ya da web adresi), `platform` (`ios` / `android`), `bitis` (YYYY-AA-GG). Görseller `duyuru/` klasöründe durur.
