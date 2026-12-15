# Canlı Ortam ve Restoran Bağlama

Bu sayfa, testleri tamamlayıp canlı ortam kaydınız oluşturulduktan sonra yapmanız gerekenleri anlatır.

## Canlı Ortam Bilgileri

Canlı ortam kaydınız, portaldaki "Canlı ortama gönder" adımıyla oluşturulur. Test ortamındaki ayarlarınız (uç noktalar, başlık adı, seçenekler) aynen aktarılır; yalnızca aşağıdakiler farklıdır:

- **Api-Key**: Canlı ortam için yeni bir anahtar üretilir ve portalda bir kez gösterilir. Test anahtarı canlıda geçerli değildir.
- **Base URL**: Ayarlar sayfasında canlı ortam adresi girdiyseniz o adres, girmediyseniz test adresiniz kullanılır.
- **Durum bildirimi adresi**: `https://api.sepettakip.com/courier-company/package`

Durum bildirimlerinde başlıklar test ortamıyla aynıdır, yalnızca anahtar değişir:

```json
{
  "Courier-Company": "<COURIER_COMPANY_KEY>",
  "Api-Key": "<CANLI_ORTAM_API_KEY>"
}
```

Kaydınız önce **pasif** açılır. Ekibimiz kontrol edip aktifleştirdiğinde firmanız restoran panelinde seçilebilir hale gelir. Aktifleştirmeden önce restoranlar firmanızı göremez ve sipariş aktarılmaz.

## Restoranı Bağlama

Her restoran firmanıza ayrı ayrı bağlanır. Akış şöyledir:

1. **Restoranın erişim bilgilerini üretin.** Restoranla anlaşma yaptığınızda, ona kendi sisteminizde geçerli olan erişim bilgilerini (varsayılan olarak `username` ve `password`) verin. `username` olarak restoranın Sepettakip ID'sini kullanmanızı öneririz; `password` her restoran için ayrı üretilmelidir.
2. **Restoran bilgileri Sepettakip paneline girer.** Restoran, Sepettakip panelindeki kurye firması entegrasyonu ekranında firmanızı seçer ve bu bilgileri girer.
3. **Bilgileri doğrularız.** Sepettakip, girilen bilgileri canlı ortamdaki kimlik doğrulama ucunuza (`check-credentials`) gönderir. Servisiniz 200 dönerse entegrasyon kaydedilir; aksi halde restorana hata gösterilir.
4. **Sipariş aktarımı başlar.** Restoran sipariş aktarımını açtıktan sonra siparişleri paket oluşturma ucunuza (`create-package`) iletilir. Her istekte restoranın erişim bilgileri `auth` alanında gönderilir; siparişin hangi restorana ait olduğunu buradan anlarsınız.
5. **Durum bildirimlerini gönderin.** Her sipariş için durum değişikliklerini canlı ortam bildirim adresine, canlı ortam anahtarınızla gönderin.

Restoran entegrasyonu kaldırırsa sipariş aktarımı durur ve erişim bilgileri silinir. Yeniden bağlanmak için aynı bilgileri tekrar girmesi yeterlidir.

## Canlıya Geçişten Sonra Değişiklik

Kaydınız aktifleştirildikten sonra adres, uç nokta veya ayar değişiklikleri portal üzerinden canlıya aktarılamaz. Bu tür değişiklikler için [İletişim](contact.md) sayfasındaki teknik destek adresine yazın.
