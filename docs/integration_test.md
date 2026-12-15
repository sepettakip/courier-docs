# Entegrasyon Testi ve Sandbox

Sepettakip, entegrasyon sürecini hızlandırmak ve geliştirdiğiniz servisleri kendi kendinize test edebilmeniz (Self-Check) için bir dizi **Tetikleyici API (Trigger Endpoints)** sunar.

Bu servislerin çalışma mantığı şöyledir:

- Siz (Kurye Firması), aşağıdaki test endpointlerine istek gönderirsiniz.
- Sepettakip, bu isteği alır ve gerçek bir restoran davranışı sergileyerek sizin Base URL olarak tanımladığınız sisteme ilgili isteği (Örn: Sipariş Oluşturma) gönderir.
- Böylece, canlı bir restorana ihtiyaç duymadan entegrasyonunuzu uçtan uca test edebilirsiniz.

Not: Test servislerinin tamamı test ortamında çalışır. Production ortamında kullanılamaz.

**Kurye Entegrasyon Paneli** ([courier-partner.sepettakip.com](https://courier-partner.sepettakip.com)): Aşağıdaki servislerin tamamını kod yazmadan, test ortamı bilgilerinizle giriş yaptığınız portal üzerinden de kullanabilirsiniz. Portalda ayrıca servis adreslerinizi ve ayarlarınızı düzenleyebilir, test kontrollerinin durumunu görebilir ve tüm kontroller başarılı olduğunda canlı ortam kaydınızı oluşturabilirsiniz.

**Test API Base URL**: `https://test-api.sepettakip.com`

Courier-Company ve Api-Key bilgileri size e-posta ile iletilecektir. Portala da bu bilgilerle giriş yaparsınız.

Not: Servisler bazen HTTP 502 (Bad Gateway) hatası dönebilir. Bu durumda 30 saniye bekleyip isteği tekrar göndermeniz önerilir.

## Erişim Belirteci Doğrulama

Geliştirdiğiniz Check Credentials (Kimlik Doğrulama) servisinin doğru çalışıp çalışmadığını test etmek için kullanılır. Bu endpointi çağırdığınızda, Sepettakip sizin sisteminize bir doğrulama isteği gönderir.

**Ayrıca, bu doğrulama işlemini yapmadan siparişler tarafınıza aktarılmaz.**

**Endpoint**: `/courier-company/test/check-credentials`  
**Method**: `POST`  
**Request Body**:

```json
{
  "credentials": {
    "username": "789",
    "password": "superSecret123"
  }
}
```

## Erişim Belirtecini Silme

Test restoranına eklenen erişim bilgileri silinmek istendiğinde bu servis kullanılır.

**Endpoint**: `/courier-company/test/check-credentials`  
**Method**: `DELETE`

## Test Siparişlerini Listeleme

Son 7 gün içinde oluşturulan test siparişlerini sayfalı olarak listeler.

**Endpoint**: `/courier-company/test/package`  
**Method**: `GET`

## Test Sipariş Oluşturma

Sisteminizin sipariş alma (Create Package) kapasitesini test etmek için kullanılır. Gönderdiğiniz JSON içeriğindeki verilerle sanal bir sipariş oluşturulur ve bu sipariş sizin create-package servisinize gerçek bir istek olarak iletilir.

**Endpoint**: `/courier-company/test/package`  
**Method**: `POST`  
**Request Body**:

```json
{
    "amount": 150.00,
    "name": "Hüdaverdi Allahaldı",
    "phone": "05555555555",
    "city": "İstanbul",
    "town": "Üsküdar",
    "neighborhood": "Burhaniye",
    "description": "Civanali",
    "building_no": "GoFody",
    "floor": "1",
    "door_number": "2",
    "latitude": 43.44214579905264,
    "longitude": 21.365578112422366,
    "payment_type": "cash"
}
```

**Not**: 15 saniyede bir test sipariş oluşturabilirsiniz.

## Test Sipariş Güncelleme

Oluşturduğunuz bir test siparişinin, restoran tarafından iptal edilmesi senaryosunu simüle eder.

**Endpoint**: `/courier-company/test/package/:package_id`  
**Method**: `PATCH`  
**Request Body**:

```json
{
    "package_id": "2651",
    "status": "cancel"
}
```

**Not**: Sadece iptal isteği test edilebilir.

## Test Siparişleri Logları

Test ortamında oluşturulan siparişler ve yapılan işlemlerle ilgili log kayıtlarını görüntülemek için bu servisi kullanabilirsiniz. Filtre verilmezse son 3 saat içinde gerçekleşen işlemleri döndürür; `order_id` veya `package_id` verilirse o siparişin tüm kayıtlarını döndürür.

**Endpoint**: `/courier-company/test/log`  
**Method**: `GET`  
**Query Params**:

- `order_id` (opsiyonel): Belirli bir siparişin loglarını filtreler.
- `package_id` (opsiyonel): Belirli bir paketin loglarını filtreler.
- `direction` (opsiyonel): İletişim yönünü filtreler (`request` veya `response`).
- `action` (opsiyonel): İşlem türünü filtreler (örn. `create_package`, `cancel_package` vb.).

**Dönen Yanıt**:

```json
[
  {
    "package_id": "2651",
    "action": "create",
    "direction": "inbound",
    "payload": { /* gönderilen veri */ },
    "meta": { /* ek bilgiler */ },
    "created_at": "2024-06-07T12:34:56Z"
  }
]
```

**Notlar**:

- Sadece test ortamında kullanılabilir.
- `order_id` veya `package_id` verilmezse son 3 saat içindeki loglar döndürülür.
- Filtreleme parametreleri opsiyoneldir, kullanılmazsa tüm loglar listelenir.
- Test restoranı atanmamış kurye firmaları loglara erişemez.
