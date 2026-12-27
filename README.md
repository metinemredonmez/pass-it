# Passit

Agent-native görev platformu: işi agent'a paslarsın ("pass it").

Dünya standardında bir yapılacaklar uygulaması; farkı agent'ların görev alabilen aktörler olması. Kullanıcı görevi agent'a devreder, agent çalışır, takılırsa sorar, dış etkili her adımı onaya sunar.

**Durum (2026-12-06):** kapsam ve mimari taslağı v0.1 hazır. Kod yok. Açık kararlar `docs/13-kararlar.md` içinde.

## Kurulum

Projenin aslı GitHub'dadır; lokal klasör geçici kopyadır.

```bash
gh repo clone metinemredonmez/pass-it
```

Şu an yalnızca belgeler var: kurulacak bağımlılık, çalıştırılacak build ya da test yok ve `.env` gerekmiyor. Kod yazılmaya başlanınca kurulum adımları buraya, değişken adları `.env.example` dosyasına eklenir.

Devam etmek için klasörü Claude Code'da aç ve önce `DEVAM_PROMPTU.md` dosyasını okut.

## Belgeler

| Dosya | İçerik |
|---|---|
| [docs/00-isim-ve-domain.md](docs/00-isim-ve-domain.md) | İsim (Passit) ve `.app` kontrolü |
| [docs/01-ozet.md](docs/01-ozet.md) | Ürün özeti, ilkeler, teslim edilecek yüzeyler |
| [docs/02-dunya-ornekleri.md](docs/02-dunya-ornekleri.md) | Todoist, Things, TickTick, Linear, Sunsama, Motion, Akiflow, Notion: neyi alıyoruz |
| [docs/03-ozellikler.md](docs/03-ozellikler.md) | Fazlı tam özellik listesi (F1, F2, F3) |
| [docs/04-mimari.md](docs/04-mimari.md) | Servisler, altyapı, senkron modeli, agent çalışma döngüsü |
| [docs/05-veri-modeli.md](docs/05-veri-modeli.md) | Ana tablolar |
| [docs/06-api.md](docs/06-api.md) | Uç nokta listesi (Swagger'a girecek) |
| [docs/07-bildirimler.md](docs/07-bildirimler.md) | E-posta, push, uygulama içi bildirim matrisi |
| [docs/08-admin-loopo.md](docs/08-admin-loopo.md) | Admin ekranları ve Loopo eşlemesi |
| [docs/09-istemciler.md](docs/09-istemciler.md) | Web, masaüstü (Tauri), mobil (Expo) |
| [docs/10-guvenlik.md](docs/10-guvenlik.md) | Güvenlik kontrolleri |
| [docs/11-yol-haritasi.md](docs/11-yol-haritasi.md) | Fazlar ve kabul ölçütleri |
| [docs/12-mevcut-projeler.md](docs/12-mevcut-projeler.md) | Masaüstündeki projelerden yeniden kullanım |
| [docs/13-kararlar.md](docs/13-kararlar.md) | Onay bekleyen kararlar |
| [docs/14-mvp.md](docs/14-mvp.md) | MVP: backend, AI servisi, web, admin; diller ve kapsam |
| [docs/Kapsam-ve-Mimari.pdf](docs/Kapsam-ve-Mimari.pdf) | Aynı içeriğin PDF hali |

## Planlanan yapı

```
apps/web        Kullanıcı uygulaması (React + Vite)
apps/admin      Yönetim paneli (Next.js + BFF + Loopo)
apps/desktop    Tauri 2 (F2, MVP'de yok)
apps/mobile     Expo (F3, MVP'de yok)
services/core-api   NestJS + Prisma + PostgreSQL + Redis
services/ai         FastAPI + worker, MCP sunucusu
services/notify     BullMQ worker: e-posta, push, webhook
packages/sdk, sync, ui, email
```
