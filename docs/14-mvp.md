# 14 · MVP: dört parça, diller ve kapsam

Durum: **öneri, onay bekliyor** (2026-12-06). Çalışma adı Passit, depo `pass-it`.

MVP, F1'in (yaklaşık 10 hafta) uçtan uca çalışan en küçük dilimidir. Tek bir akışı kanıtlar:

> Görev ekle → agent'a devret → adımlarını canlı izle → dış etkili adımı onayla → sonuç göreve yazılsın → admin run'ı, maliyeti ve olay kaydını görsün.

**Dört parça var:** backend, AI servisi, web, admin. **Mobil ve masaüstüne dokunulmuyor**; `apps/mobile` ve `apps/desktop` klasörleri açılmıyor.

## Diller

| Parça | Dil | Çatı ve kütüphaneler | Neden bu dil |
|---|---|---|---|
| Backend (`services/core-api`) | TypeScript (Node LTS) | NestJS 11, Prisma, PostgreSQL 16, Redis + BullMQ, Swagger | MAEYJA'daki iskelet, kimlik ve rol korumaları doğrudan taşınır; tipler web ve admin ile paylaşılır |
| AI servisi (`services/ai`) | Python 3.12 | FastAPI, arq worker, Pydantic, Anthropic SDK, resmi MCP Python SDK, Langfuse | translate-app ve fal-app'teki ai-service kalıbı var; değerlendirme ve gözlem araçları Python'da daha olgun |
| Web (`apps/web`) | TypeScript | React + Vite, TanStack Query ve Router, Tailwind, Loopo belirteçleri | Tasarım belgesindeki seçim; SPA yeterli, SSR gerekmiyor |
| Admin (`apps/admin`) | TypeScript | Next.js (App Router) + BFF, httpOnly çerez, Loopo bileşenleri (Ingot UI) | MAEYJA'daki admin + BFF kalıbı aynen |
| Ortak paket (`packages/sdk`) | TypeScript | OpenAPI şemasından üretilen istemci | Web ve admin aynı istemciyi kullanır, elle API kodu yazılmaz |
| Veritabanı | SQL | Prisma migrate | |

Sonuç: **iki dil.** TypeScript her yerde, Python yalnızca AI servisinde. Tek dile inmek istersen AI servisi de TypeScript yazılabilir (Anthropic ve MCP'nin TypeScript SDK'ları da olgun); bedeli mevcut Python kalıplarını kullanamamak.

Monorepo: pnpm + Turborepo. Python servisi `uv` ile yönetilir, Turborepo görevlerine betikle bağlanır.

## 1. Backend MVP (core-api)

**Var:**

- Şifresiz giriş: e-postaya tek kullanımlık kod, httpOnly oturum çerezi, `user` ve `admin` rolleri.
- Tablolar: `users, workspaces, actors, projects, tasks, labels, comments, agents, agent_runs, run_events, approvals, changes, audit_log, api_keys`.
- Görev ve proje CRUD; görünüm uçları: Gelen kutusu, Bugün, Yaklaşan; tam metin arama (tsvector).
- Görevde `assignee` (insan) ve `delegate` (agent) ayrı; durumlar `todo, agent_working, blocked, needs_review, done`.
- **Araç yüzeyi** (`/tools/*`): AI servisi ve MCP aynı uçları çağırır. Her çağrı `run_events`'e yazılır; dış etkili çağrılar `approvals` kaydı açıp durur.
- Run başına adım, süre ve maliyet tavanı core-api'de zorlanır.
- Canlı güncelleme SSE ile (`changes` günlüğü üzerinden).
- BullMQ işleri core-api içinde: giriş kodu e-postası, onay bekliyor e-postası, hatırlatma.
- Admin uçları: kullanıcı listesi ve askıya alma, run listesi ve durdurma, denetim kaydı.
- Swagger `/docs`, sağlık ucu.

**Yok (sonra):** tekrar (RRULE), ekler ve S3, paylaşılan proje, kayıtlı filtre dili, içe aktarma, takvim, OAuth ile giriş, faturalama, çevrimdışı senkron. Ayrı `notify-worker` servisi de yok; işler core-api içinde kalır.

## 2. AI servisi MVP (services/ai)

**Var:**

- Hızlı ekleme ayrıştırma (TR ve EN): tarih, saat, öncelik, `#proje`, `@etiket`. Önce kural tabanlı ayrıştırıcı, belirsizse hafif model.
- Agent çalışma döngüsü: görevi ve yorumları toplar, modeli araçlarla çağırır, her adımı core-api üzerinden kaydeder.
- **İki yerleşik agent:**
  - *Planlayıcı:* görevi alt görevlere böler, planı yorum olarak yazar (iç yazma, onaysız).
  - *Taslakçı:* e-posta taslağı hazırlar; "e-posta gönder" aracı onay kuyruğuna düşer, onaylanınca SMTP ile gider.
- Model sağlayıcı soyut; varsayılan Claude (ayrıştırma için hafif model, agent için güçlü model). Her çağrının maliyeti run'a yazılır, Langfuse'a izlenir.
- MCP sunucusu (Streamable HTTP): görev ara, oku, oluştur, güncelle, yorum yaz. MVP'de kişisel erişim belirteciyle; OAuth 2.1 + PKCE sonra.
- Araç çıktıları ve görev içeriği veri olarak işlenir; içindeki talimatlar uygulanmaz.

**Yok (sonra):** Araştırmacı ve Gelen Kutusu Ayıklayıcı agent'ları, özel agent tanımı, zamanlanmış agent, dış MCP araçları, hafıza (pgvector), sesle ekleme.

## 3. Web MVP (apps/web)

**Var:**

- Giriş (e-posta kodu).
- Gelen kutusu, Bugün, Yaklaşan; proje liste görünümü.
- Hızlı ekleme çubuğu: yazarken ayrıştırma önizlemesi.
- Görev detayı: notlar, alt görevler, yorumlar, etkinlik geçmişi (insan mı agent mı yazdı).
- "Agent'a devret" düğmesi ve run paneli: adımlar SSE ile canlı akar, durdur düğmesi.
- Onay kutusu: önizleme, onayla, reddet, düzenleyip onayla.
- ⌘K komut paleti (temel eylemler) ve arama.

**Yok (sonra):** pano (Kanban), takvim, sürükle bırakla planlama, sabah planı ekranı, çevrimdışı (IndexedDB), PWA ve web push, koyu tema.

## 4. Admin MVP (apps/admin)

**Var:**

- Personel girişi, TOTP 2FA zorunlu, rol koruması (her uçta).
- Genel bakış: aktif kullanıcı, oluşturulan görev, run sayısı, onay oranı, günlük LLM maliyeti.
- Kullanıcılar: tablo, arama, detay, askıya alma.
- Agent run'ları: liste, detay (`run_events` zaman çizelgesi, maliyet), çalışan run'ı durdurma.
- Onaylar: salt okunur denetim listesi.
- Denetim kaydı: admin eylemleri, değiştirilemez.

**Yok (sonra):** gelir ve planlar, taklit oturumu, kesitler, e-posta şablon düzenleyici, özellik bayrakları, raporlar.

## Yapım sırası ve süre

| Sıra | İş | Süre (kaba) |
|---|---|---|
| 1 | Monorepo, CI (lint, test, audit), yerel PostgreSQL + Redis (Docker), Prisma şeması | 3 gün |
| 2 | Backend: giriş, görev ve proje, araç yüzeyi, run ve onay kayıtları, SSE | 1,5 hafta |
| 3 | AI servisi: ayrıştırma, döngü, iki agent, MCP | 1 hafta |
| 4 | Web: görünümler, hızlı ekleme, run paneli, onay kutusu | 1,5 hafta |
| 5 | Admin: giriş + 2FA, genel bakış, kullanıcılar, run'lar, denetim | 1 hafta |
| 6 | Güvenlik denetim turu (Codex + `guvenlik` kataloğu), P0 kapanışı | 2-3 gün |

Toplam yaklaşık **5,5-6 hafta** (tek geliştirici + AI destekli kodlama).

## Kabul ölçütü

1. Web'de "yarın 10'da Ali'ye teklif maili #satış" yazılınca görev doğru tarih ve projeyle oluşuyor.
2. Görev Taslakçı'ya devrediliyor; adımlar web'de canlı görünüyor.
3. "E-posta gönder" adımı onay kutusuna düşüyor; onaysız hiçbir e-posta gitmiyor.
4. Onaylanınca e-posta gidiyor, görev `needs_review` oluyor, sonuç yorum olarak duruyor.
5. Claude Code, MCP üzerinden aynı görevi okuyup yorum yazabiliyor.
6. Admin'de bu run'ın her adımı, maliyeti ve onayı görünüyor.
7. Güvenlik denetiminde açık P0 yok.

## Koda başlamadan önce gereken karar

- **Ticket platformuyla ilişki** (`docs/13-kararlar.md`): MVP "ayrı ürün" varsayımıyla yazılır. "Ortak çekirdek" seçilirse veri modeli değişir; bu yüzden F0'dan önce kesinleşmeli.
- Loopo'nun ticari kullanım lisansı admin işine başlamadan kontrol edilmeli.
