# 07 · E-posta, push ve uygulama içi

Tek bir bildirim olayı üretilir; notify-worker kullanıcının tercihine, sessiz saatlerine ve cihaz durumuna göre kanalı seçer. Aynı olay için önce push denenir, okunmazsa e-postaya düşer. Tüm e-postalar Türkçe ve İngilizce şablonludur.

| Bildirim | Tetik | E-posta | Push | Uyg. içi |
|---|---|---|---|---|
| Giriş bağlantısı / doğrulama | Kimlik akışı | Evet | - | - |
| Hoş geldin ve kurulum | Kayıt | Evet | - | - |
| Hatırlatma | reminder.fire_at | İsteğe bağlı | Evet | Evet |
| Geciken görev | Son tarih geçti | Özet içinde | Evet | Evet |
| Sabah özeti | Kullanıcının sabah saati | Evet | Evet | - |
| Haftalık değerlendirme | Pazar akşamı | Evet | - | Evet |
| Görev atandı / @mention / yorum | İşbirliği olayı | Evet | Evet | Evet |
| Agent onay bekliyor | approval açıldı | 15 dk sonra | Evet | Evet |
| Agent soru sordu | run blocked | 15 dk sonra | Evet | Evet |
| Agent işi bitirdi / hata verdi | run sonu | İsteğe bağlı | Evet | Evet |
| Proje daveti | invite | Evet | - | Evet |
| Yeni cihaz girişi, API anahtarı | Güvenlik olayı | Evet (kapatılamaz) | - | Evet |
| Kota, ödeme, fatura | Faturalama olayı | Evet | - | Evet |

- **Sağlayıcı:** MAEYJA'daki kurulum yeniden kullanılır: e-posta SMTP, push OneSignal (soyutlanmış arayüz arkasında). Şablonlar React Email; SPF, DKIM, DMARC zorunlu.
- **Gelen e-posta:** `ekle+{token}@alanadı` adresi; yanıtla yorum ekleme desteklenir.
- **Masaüstü:** yerel işletim sistemi bildirimi, bildirimden doğrudan onayla/reddet eylemi.
- **Teslim güvencesi:** idempotent anahtar, üstel geri çekilmeli yeniden deneme, ölü mektup kuyruğu, admin'de teslim kaydı.
