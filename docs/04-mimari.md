# 04 · Servisler ve sorumluluklar

Başlangıçta **modüler monolit + iki yan servis**. Mikroservise bölmek için erken; ama AI ve bildirim tarafı farklı ölçeklendiği ve farklı dil gerektirdiği için baştan ayrı.

| Servis | Teknoloji | Sorumluluk | Arayüz |
|---|---|---|---|
| core-api | NestJS, Prisma, PostgreSQL 16 | Kimlik, görevler, projeler, senkron, izinler, faturalama, admin uçları | REST + OpenAPI 3.1, SSE/WebSocket |
| ai-service | Python 3.12, FastAPI, arq worker | Hızlı ekleme ayrıştırma, agent çalıştırma döngüsü, araç çağrıları, model yönlendirme, maliyet ölçümü | İç REST + OpenAPI, Redis olay akışı |
| mcp-gateway | ai-service içinde modül | Dış agent'lara MCP (Streamable HTTP), OAuth 2.1 + PKCE, kapsam denetimi | MCP |
| notify-worker | NestJS + BullMQ | E-posta, web push, APNs/FCM, uygulama içi, webhook teslimi, özet e-postaları | Kuyruk tüketicisi |
| scheduler | BullMQ tekrarlı işler | Hatırlatma, tekrar üretimi, sabah planı, zamanlanmış agent'lar | Kuyruk üreticisi |
| integrations | core-api modülü | Google/Outlook takvim, Gmail/Slack içe alma, gelen e-posta webhook'u | OAuth, webhook |
| web / admin | React (Vite) / Next.js + BFF | Kullanıcı uygulaması ve yönetim paneli | core-api |


## Altyapı

- **PostgreSQL:** ana veri; tam metin arama için tsvector, agent hafızası için pgvector.
- **Redis:** BullMQ kuyrukları, oran sınırlama, run olaylarının canlı yayını (Streams).
- **Nesne depolama:** S3 uyumlu; ekler için ön imzalı URL, virüs taraması kuyruğu.
- **Gözlem:** OpenTelemetry izleri, yapılandırılmış log; LLM çağrıları için Langfuse.
- **Dağıtım:** diğer projelerindeki düzen: VPS üzerinde pm2 + nginx, root olmayan servis kullanıcısı. Docker Compose yalnızca yerelde PostgreSQL ve Redis için. CI GitHub Actions.

## Senkron modeli

Her yazma işlemi sunucuda çalışma alanı başına artan bir sıra numarasıyla `changes` tablosuna eklenir. İstemci `GET /sync?since=n` ile farkı çeker, kendi çevrimdışı değişikliklerini `POST /sync` ile toplu gönderir. Çakışmada alan bazında son yazan kazanır; sıralama için kesirli indeks kullanılır. Canlı güncelleme SSE ile gelir. Agent yazmaları da aynı günlükten geçer, bu yüzden istemciler agent değişikliklerini ayrıca ele almaz.


## Agent çalışma döngüsü

| Adım | Ne olur |
|---|---|
| 1. Tetik | Kullanıcı devreder, @mention atar veya zamanlayıcı/kural tetikler; core-api bir agent_run oluşturur. |
| 2. Bağlam | ai-service görevi, proje yönergesini, ilgili yorumları ve kullanıcının hafıza notlarını toplar. |
| 3. Döngü | Model araç çağırır; her çağrı izin katmanından geçer ve run_events'e yazılır. |
| 4. Onay | Dış etkili araç çağrısı (e-posta gönder, takvim değiştir, sil) durdurulur, approvals kaydı açılır, kullanıcıya bildirim gider. |
| 5. Sonuç | Agent çıktıyı yoruma veya eke yazar; görev needs_review durumuna geçer. Soru varsa blocked olur. |
| 6. Sınırlar | Run başına adım, süre ve maliyet tavanı; aşılırsa run durur ve kullanıcıya rapor verir. |

| Araç sınıfı | Örnek | Varsayılan politika |
|---|---|---|
| Okuma | görev ara, proje oku, takvim oku, web'de ara | Serbest |
| İç yazma | görev oluştur/güncelle, yorum yaz, alt görev böl | Serbest, geri alınabilir (etkinlik günlüğü) |
| Dış etki | e-posta gönder, takvim etkinliği oluştur, webhook çağır | Her zaman onay |
| Yıkıcı | kalıcı silme, toplu güncelleme (20+ kayıt) | Her zaman onay, önizlemeli |

