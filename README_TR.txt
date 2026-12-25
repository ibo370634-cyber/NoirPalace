NOIR PALACE — Windows üzerinden IPA oluşturma (GitHub Actions)

Bu paket Xcode projesini ve otomatik IPA derleme iş akışını içerir.
IPA bu ZIP'in içinde hazır değildir. GitHub'ın macOS derleme makinesinde oluşturulur.

1) https://github.com adresinde oturum açın veya ücretsiz hesap oluşturun.
2) New repository ile yeni bir depo oluşturun. Public seçmek, ücretsiz macOS Actions kotası açısından daha kolay olabilir. Depoda README eklemeyin.
3) Bu ZIP'i Windows'ta çıkarın. İçindeki NoirPalace_iOS klasörünün içeriğini (NoirPalace klasörü, NoirPalace.xcodeproj, .github ve README_TR.txt) depoya yükleyin. .github klasörünün de yüklendiğinden emin olun.
   En kolay yöntem: depoda Add file > Upload files ile klasörlerin içeriğini sürükleyip bırakmak. GitHub web arayüzü gizli .github klasörünü göstermiyorsa GitHub Desktop kullanın.
4) Depoda Actions sekmesine girin. Solda “Build NOIR PALACE IPA” iş akışını seçin.
5) “Run workflow” düğmesine basın ve çalışmasını bekleyin.
6) İşlem yeşil tik ile tamamlanınca aynı çalıştırma sayfasının Artifacts bölümünden “NOIR_PALACE-IPA” dosyasını indirin. ZIP içindeki NOIR_PALACE.ipa dosyasını çıkarın.
7) IPA'yı Windows bilgisayarında iPhone'a yüklemek için AltServer açıkken iPhone'u USB ile bağlayın. AltStore Classic kullanıyorsanız IPA'yı iCloud Drive/Files ile iPhone'a aktarın; AltStore > My Apps > + üzerinden IPA'yı seçin. Alternatif olarak AltServer ile uyumlu bilgisayar yükleme akışı kullanabilirsiniz.

ÖNEMLİ:
- Bu iş akışı imzasız IPA üretir. AltStore kendi Apple hesabınızla yeniden imzalar.
- Ücretsiz Apple hesabıyla sideload edilen uygulamalar genellikle 7 günde bir yenilenmelidir.
- Apple ID parolanızı GitHub'a, bu projeye veya herhangi bir web sitesine yazmayın. AltStore'un kendi uygulaması/AltServer dışında paylaşmayın.
- Bu yerel WKWebView paketi HTML arayüzünü cihazda açar. HTML içindeki sunucuya bağlı kayıt/giriş gibi özellikler sunucu mevcut değilse çalışmayabilir.
- GitHub Actions macOS kotası/erişimi hesabınıza ve depo görünürlüğüne göre değişebilir.
