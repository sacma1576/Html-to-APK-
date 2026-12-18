# HTML → APK

1. HTML dosyanı `app/src/main/assets/index.html` ile değiştir (CSS, JS, resimler aynı klasöre).
2. Uygulama adı: `app/src/main/res/values/strings.xml`
3. Projeyi (gizli `.github` klasörü dahil) yeni bir GitHub deposuna yükle.
4. Depoda Actions sekmesi → "Build APK" otomatik çalışır (3-5 dk).
5. Bitince çalıştırmanın altındaki Artifacts bölümünden `app-debug-apk` dosyasını indir, ZIP'ten çıkar, telefona kur.

Alternatif: klasörü Android Studio ile açıp Build > Build APK(s) de yapabilirsin.
