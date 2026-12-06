# Devam promptu (2026-12-06)

## Nerede kaldık

- Kapsam ve mimari taslağı v0.1 yazıldı (`docs/01` - `docs/13`, PDF dahil).
- Dünya örnekleri incelendi; admin teması olarak Ingot UI Loopo seçildi.
- Masaüstündeki projelerin kök dosyalarına bakılarak yığın mevcut projelerle hizalandı.
- İsim seçilmedi. `.app` kontrolünün sonucu `docs/00-isim-ve-domain.md` içinde: denenen tek kelimelik adların hepsi dolu.
- Kod yok. Depo başlatıldı ve https://github.com/metinemredonmez/pass-it adresine pushlandı (public, Emre'nin kararı).
- MVP önerisi yazıldı: `docs/14-mvp.md`. Dört parça (backend, AI servisi, web, admin); **mobile dokunulmuyor**. Diller: TypeScript + Python (yalnızca AI servisi).

## Emre'den beklenen kararlar

1. **İsim.** İngilizce, basit, `.app`.
2. **Ticket platformuyla ilişki.** Ayrı ürün mü (öneri), yoksa görev motoru `~/Desktop/jira` altındaki ticket ve iş emri platformunun ortak çekirdeği mi? İkincisi veri modelini değiştirir.
3. `docs/13-kararlar.md` içindeki diğer varsayılanlar (Tauri, önce birey ve küçük ekip, kredi bazlı gelir modeli, iyzico).

## Sıradaki iş: F0 (1 hafta)

Kapsam `docs/14-mvp.md` ile daraltıldı; F0 oradaki yapım sırasının 1. adımıdır.

1. Monorepo iskeleti (pnpm + Turborepo), `apps/*`, `services/*`, `packages/*`.
2. `services/core-api`: NestJS + Prisma şeması (`docs/05-veri-modeli.md`), Swagger `/docs`, sağlık ucu.
3. Kimlik: şifresiz giriş, oturum, rol koruması (MAEYJA'daki kalıp).
4. `apps/admin`: Next.js + BFF, Loopo kurulumu (lisansı önce kontrol et), giriş + boş genel bakış.
5. CI: lint, test, `npm audit`.
6. Kabul: giriş yapılıyor, Swagger açılıyor.

## Loopo notları

- React kodu + Figma; yazı tipi Geist; vurgu `#fd4b23`; yalnızca açık tema; mobil ekran yok.
- Sayfada yazılım lisansı belirtilmemiş: ticari kullanımdan önce indirme koşullarını kontrol et.
- Ingot UI'ın MCP sunucusu var (init_project, get_design_system, scaffold_screen, add_components, get_chart ...): ekranları Claude Code içinden iskeletlemek için kullanılabilir.
