# 09 · Web, masaüstü ve mobil

|   | Web | Masaüstü (Tauri 2) | Mobil (Expo) |
|---|---|---|---|
| Paylaşılan | Üretilmiş API SDK'sı, tipler, filtre ayrıştırıcı, senkron motoru tek TypeScript paketinde | Aynı paket + web arayüzünün tamamı | Aynı paket; arayüz yeniden yazılır |
| Yerel veri | IndexedDB | SQLite | SQLite |
| Platforma özel | PWA kurulumu, web push, ⌘K | Global hızlı ekleme kısayolu, tepsi/menü çubuğu, yerel bildirim eylemleri, otomatik güncelleme, derin bağlantı | Widget, paylaşım uzantısı, konum hatırlatması, sesle ekleme, Siri/kısayol eylemleri |
| Faz | F1 | F2 | F3 |

Monorepo düzeni (pnpm + Turborepo): `apps/web, apps/admin, apps/desktop, apps/mobile, services/core-api, services/ai, services/notify, packages/sdk, packages/sync, packages/ui, packages/email`.

