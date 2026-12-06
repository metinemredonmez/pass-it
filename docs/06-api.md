# 06 · Uç nokta listesi (OpenAPI / Swagger)

Tüm uçlar `/v1` altında, JSON, imleç tabanlı sayfalama, hata gövdesi RFC 9457. core-api Swagger arayüzü `/docs`, şema `/openapi.json`; ai-service kendi şemasını yayınlar ama dışarı açılmaz. İstemci SDK'ları şemadan üretilir, böylece web, masaüstü ve mobil aynı tipleri kullanır.


## Kimlik ve hesap

| Metot | Yol | Açıklama |
|---|---|---|
| `POST` | `/auth/magic-link` | Giriş bağlantısı gönder |
| `POST` | `/auth/verify` | Bağlantıyı doğrula, oturum aç |
| `GET` | `/auth/oauth/{provider}` | Google / Apple / Microsoft ile giriş |
| `POST` | `/auth/refresh · /auth/logout` | Belirteç yenile, oturum kapat |
| `POST` | `/auth/2fa/enroll · /auth/2fa/verify` | TOTP ve passkey |
| `GET PATCH` | `/me` | Profil ve ayarlar |
| `GET DELETE` | `/me/sessions/{id}` | Aktif cihazlar |
| `CRUD` | `/me/api-keys` | Kişisel erişim belirteçleri |


## Çalışma alanı

| Metot | Yol | Açıklama |
|---|---|---|
| `CRUD` | `/workspaces` | Çalışma alanları |
| `CRUD` | `/workspaces/{id}/members` | Üyeler ve roller |
| `POST` | `/workspaces/{id}/invites` | Davet gönder |


## Görevler

| Metot | Yol | Açıklama |
|---|---|---|
| `GET` | `/tasks?filter=&view=&cursor=` | Listeleme; filtre sorgu dili destekli |
| `POST` | `/tasks` | Oluştur |
| `POST` | `/tasks/quick-add` | Doğal dil metninden görev(ler) |
| `GET PATCH DELETE` | `/tasks/{id}` | Oku, güncelle, çöpe at |
| `POST` | `/tasks/{id}/complete · /reopen` | Tamamla, geri aç |
| `POST` | `/tasks/{id}/move` | Proje, başlık veya sıra değiştir |
| `POST` | `/tasks/{id}/delegate` | Agent'a devret, run başlat |
| `POST` | `/tasks/batch` | Toplu işlem |
| `CRUD` | `/tasks/{id}/comments` | Yorumlar |
| `CRUD` | `/tasks/{id}/reminders` | Hatırlatmalar |
| `POST` | `/tasks/{id}/attachments` | Ön imzalı yükleme URL'i |
| `GET` | `/tasks/{id}/activity` | Etkinlik geçmişi |


## Yapı ve görünümler

| Metot | Yol | Açıklama |
|---|---|---|
| `CRUD` | `/areas · /projects · /projects/{id}/sections` | Hiyerarşi |
| `CRUD` | `/labels · /filters · /templates` | Etiket, kayıtlı filtre, şablon |
| `GET` | `/views/today · /upcoming · /anytime · /someday` | Hazır görünümler |
| `GET` | `/search?q=` | Tam metin arama |
| `GET` | `/calendar?from=&to=` | Görev + dış takvim etkinlikleri |


## Planlama

| Metot | Yol | Açıklama |
|---|---|---|
| `POST` | `/planning/daily` | Sabah planı önerisi üret |
| `POST` | `/planning/daily/accept` | Öneriyi uygula |
| `POST` | `/planning/shutdown` | Akşam kapanışı |
| `CRUD` | `/focus-sessions` | Odak zamanlayıcı kayıtları |


## Agent'lar

| Metot | Yol | Açıklama |
|---|---|---|
| `CRUD` | `/agents` | Agent tanımları |
| `GET` | `/agents/tools` | Kullanılabilir araç kataloğu |
| `GET POST` | `/runs` | Run listesi, elle başlatma |
| `GET` | `/runs/{id}` | Run detayı |
| `GET` | `/runs/{id}/events (SSE)` | Canlı adım akışı |
| `POST` | `/runs/{id}/cancel · /retry · /reply` | Durdur, yeniden dene, soruyu yanıtla |
| `GET` | `/approvals` | Bekleyen onaylar |
| `POST` | `/approvals/{id}/approve · /reject` | Karar; düzenlenmiş girdi kabul eder |
| `CRUD` | `/mcp-servers` | Kullanıcının eklediği dış MCP sunucuları |


## Bildirim ve entegrasyon

| Metot | Yol | Açıklama |
|---|---|---|
| `GET` | `/notifications` | Uygulama içi bildirimler |
| `POST` | `/notifications/read` | Okundu işaretle |
| `GET PUT` | `/notification-preferences` | Kanal ve tür bazlı tercihler |
| `POST DELETE` | `/devices` | Push belirteci kaydı |
| `GET` | `/integrations` | Bağlı hesaplar |
| `GET` | `/integrations/{provider}/connect` | OAuth başlat |
| `POST` | `/inbound/email` | Gelen e-posta webhook'u (imzalı) |
| `CRUD` | `/webhooks` | Giden webhook abonelikleri |


## Senkron ve veri

| Metot | Yol | Açıklama |
|---|---|---|
| `GET` | `/sync?since=` | Değişiklik farkı |
| `POST` | `/sync` | Çevrimdışı değişiklikleri gönder |
| `GET` | `/stream (SSE)` | Canlı değişiklik akışı |
| `POST` | `/import/{source}` | Todoist, TickTick, Things, CSV |
| `POST` | `/export` | Tüm veriyi dışa aktar |


## Admin (ayrı kapsam, /admin öneki)

| Metot | Yol | Açıklama |
|---|---|---|
| `GET` | `/admin/metrics/overview` | DAU, görev, run, maliyet, gelir |
| `GET PATCH` | `/admin/users · /admin/users/{id}` | Arama, askıya alma, plan değiştirme |
| `POST` | `/admin/users/{id}/impersonate` | Destek amaçlı, süreli ve denetim kayıtlı |
| `GET` | `/admin/workspaces` | Çalışma alanları ve kullanım |
| `GET` | `/admin/runs · /admin/runs/{id}` | Tüm run'lar, hata ve maliyet analizi |
| `CRUD` | `/admin/agents · /admin/models` | Yerleşik agent'lar, model ve fiyat tablosu |
| `CRUD` | `/admin/plans · /admin/feature-flags` | Planlar, kotalar, özellik bayrakları |
| `CRUD` | `/admin/email-templates` | E-posta şablonları ve önizleme |
| `GET` | `/admin/deliveries` | Bildirim teslim ve hata kayıtları |
| `GET` | `/admin/audit-log` | Denetim günlüğü |
| `CRUD` | `/admin/staff · /admin/roles` | Personel ve izinler |


## AI servisi (iç)

| Metot | Yol | Açıklama |
|---|---|---|
| `POST` | `/internal/parse` | Hızlı ekleme metnini yapılandır |
| `POST` | `/internal/runs` | Run başlat |
| `POST` | `/internal/runs/{id}/resume` | Onay veya yanıt sonrası devam |
| `POST` | `/internal/plan-day` | Günlük plan önerisi |
| `POST` | `/internal/embed` | Hafıza ve arama için gömme |
| `MCP` | `/mcp` | Dış agent'lar için araç yüzeyi (OAuth) |

