# API Key Yönetimi

Bu doküman, Panel.go içinde API key tabanlı erişimin nasıl yönetileceğini anlatır.

## Genel Bakış

Panel.go iki şekilde API key destekler:

1. Konfigürasyon/env tabanlı başlangıç ayarı
2. Panel içinden yönetilen dinamik API key ayarı (önerilen)

Yeni akışla birlikte API key ayarları veritabanına kaydedilir ve uygulama restart edilmeden aktif middleware konfigürasyonu güncellenir.

## Nereden Yönetilir?

Varsayılan sayfa:

- Sayfa slug: `api-settings`
- UI yolu: `/api-settings`
- API save endpoint: `POST /api/pages/api-settings`

Bu sayfa otomatik kayıt edilir ve sadece `admin` role sahip kullanıcılar tarafından erişilebilir.

## Sayfadaki Alanlar

- `api_key_enabled`: API key doğrulamasını aç/kapatır
- `api_key_header`: Header adı (varsayılan: `X-API-Key`)
- `api_keys`: Kabul edilen key listesi (satır satır)

Ek olarak OpenAPI linkleri read-only gösterilir:

- `/api/openapi.json`
- `/api/docs`
- `/api/docs/redoc`
- `/api/docs/rapidoc`

## Çalışma Şekli

Kaydetme sonrası:

1. Ayarlar `settings` tablosuna yazılır
2. Panel, aktif API key middleware konfigürasyonunu anında yeniler
3. Yeni key/header kombinasyonu hemen kullanılabilir

Restart gerekmez.

## Depolanan Setting Anahtarları

- `api_key_enabled` (`boolean`)
- `api_key_header` (`string`)
- `api_keys` (`json array`)

Not: `api_keys` string alanında JSON dizi olarak saklanır.

## Key Formatı

UI tarafında `api_keys` alanına birden fazla key şu formatlarla girilebilir:

- Her satıra bir key (önerilen)
- Virgül ile ayırma
- Noktalı virgül ile ayırma

Kaydetme sırasında boş/duplike değerler temizlenir.

## Örnek Kullanım (cURL)

### Geçerli key ile resource listesi

```bash
curl -H "X-API-Key: client-secret-key" \
  http://localhost:8080/api/resource/users
```

### Özel header ile kullanım

```bash
curl -H "X-App-Key: client-secret-key" \
  http://localhost:8080/api/resource/users
```

### Geçersiz key

```bash
curl -H "X-API-Key: wrong-key" \
  http://localhost:8080/api/resource/users
```

Beklenen cevap: `401 Unauthorized`

## Auth Davranışı

Bir istek geçerli API key ile doğrulanırsa:

- Session middleware isteği kabul eder
- Context içine sentetik bir kullanıcı (`Role: admin`) yerleştirilir
- Session gerektiren API endpoint'lerine erişim sağlanır

Bu davranış özellikle server-to-server entegrasyonlar için tasarlanmıştır.

## Güvenlik Notları

- API key'leri güçlü, uzun ve rastgele üretin
- Key'leri düzenli rotate edin
- Gerekiyorsa header adını özelleştirin
- Üretimde HTTPS zorunlu kullanın
- API key erişimi olan servisleri ağ seviyesinde sınırlayın (allowlist/VPN)

## Konfigürasyon + Runtime Önceliği

Başlangıçta temel değerler `Config.APIKey` ve `PANEL_API_KEY` üzerinden alınır.
DB'de `api_key_*` ayarları varsa runtime konfigürasyonu bunlarla override edilir.

## Gizlilik

API key ayarları frontend init payload'ına dahil edilmez.
Yani `window.Init.settings` içinde `api_key_enabled`, `api_key_header`, `api_keys` yayınlanmaz.

## İlgili Dosyalar

- `pkg/panel/default_api_page.go`
- `pkg/panel/api_key_settings.go`
- `pkg/middleware/api_key.go`
- `pkg/panel/page_routes.go`
- `pkg/handler/auth/handler.go`
- `pkg/panel/api_key_page_test.go`

