# Kurye Entegrasyonu Test Checklist

Bu kontroller Kurye Entegrasyon Paneli'nda otomatik olarak takip edilir; portaldaki "Genel Bakış" sayfasında her kontrolün güncel durumunu ve nasıl tetikleneceğini görebilirsiniz. Tüm kontroller başarılı olduğunda canlı ortam kaydınızı portal üzerinden oluşturabilirsiniz.

Kontroller, ayarlarınızı en son değiştirdiğiniz andan sonraki istek ve bildirimlere göre hesaplanır. Davranışı etkileyen bir ayarı (adres, uç nokta, başlık adı vb.) değiştirirseniz kontrolleri yeniden yapmanız gerekir.

## Sepettakip'in Gönderdiği İstekler

Kod     | Kontrol                                                                 | Nasıl tetiklenir
------- | ----------------------------------------------------------------------- | -----------------------------------------------
CC-01   | Doğru bilgilerle kimlik doğrulama 2xx döner.                            | Portal → Kimlik doğrulama testi (geçerli bilgiler)
CC-02   | Hatalı bilgilerle kimlik doğrulama 4xx döner.                           | Portal → Kimlik doğrulama testi (geçersiz bilgiler)
ORD-01  | Sipariş oluşturma 2xx döner.                                            | Portal → Test Siparişleri → Geçerli sipariş
ORD-02  | Hatalı sipariş 4xx ve dokümandaki `error_code` değerlerinden birini döner. | Portal → Test Siparişleri → Hatalı adres
CNL-01  | Sipariş iptali 2xx döner.                                               | Portal → Test Siparişleri → İptal et

## Sizin Gönderdiğiniz Durum Bildirimleri

Kod    | Bildirim
------ | -------------------------------------------------
WH-01  | `assigned` — kurye atandı / yola çıktı
WH-02  | `picked_up` — paket restorandan teslim alındı
WH-03  | `delivered` — paket müşteriye teslim edildi
WH-04  | `canceled` — kabul edilen sipariş sonradan iptal edildi
WH-05  | `rejected` — sipariş kurye firması tarafından reddedildi

WH-01, WH-02 ve WH-03 aynı sipariş üzerinden sırasıyla; WH-04 ve WH-05 ise ayrı test siparişleri üzerinden gönderilmelidir. Bildirimin kontrol listesine yansıması için Sepettakip'in bildirimi kabul etmesi (2xx) gerekir.
