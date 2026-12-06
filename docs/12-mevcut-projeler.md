# 12 · Masaüstündeki projelerinden yeniden kullanım

Masaüstündeki proje klasörlerinin kök dosyalarına (README, CLAUDE.md, package.json) ve klasör yapılarına baktım. Ortak bir ev yığını zaten oluşmuş; bu ürün de aynı yığına oturuyor, bu yüzden sıfırdan başlamıyoruz.

| Proje | Gördüğüm | Bu üründe kullanımı |
|---|---|---|
| maeyja | NestJS 11 + Prisma + PostgreSQL backend; Next.js admin (Tailwind, shadcn, TOTP MFA); BFF + httpOnly çerez; iyzico, OneSignal, SMTP; pm2 + nginx | core-api iskeleti, kimlik ve rol korumaları, admin BFF katmanı, bildirim sağlayıcıları, abonelik ödemesi, dağıtım betikleri |
| atlas | Fastify API, Prisma, Redis + BullMQ zamanlanmış işler (cron, Europe/Istanbul), Swagger, sunucu taraflı oturum | scheduler ve worker kalıbı, Swagger yayın düzeni, oturum modeli |
| translate-app | pnpm monorepo: api (FastAPI), gateway (WebSocket), mobile, panel, web; Apple/Google ve e-posta koduyla giriş, dönen refresh token, hesap silme, kota defteri, kullanım ve maliyet kaydı | ai-service iskeleti, kota ve maliyet defteri (agent kredisi), mobil kimlik akışı, hesap silme |
| fal-app (Yedi Oda) | Turborepo: admin, ai-service, backend, gpu-service, mobile (Expo 54), web; paylaşılan paket | Monorepo düzeni ve paylaşılan paket kalıbı, Expo yapılandırması, mağaza yayın deneyimi |
| learning-eng | NestJS (ESM, Vitest, Drizzle) + Expo Router; prompts/ ve evals/ klasörleri | Agent istemlerini ve kalite testlerini depoda sürümleme düzeni |
| jira/ (2 PDF) | Merkezi ticket ve iş emri platformu ile güvenlik ve BT iş emri platformu tasarımları (3 Aralık) | Doğrudan komşu ürün: ticket'tan çıkan iş emri, kişinin görev listesine düşebilir. İlişki aşağıda karar olarak duruyor |
| Ortak süreç | docs/ altında numaralı belgeler, CLAUDE.md ve AGENTS.md, DEVAM_PROMPTU devir notları, Codex denetim promptları ve raporları | Aynı belge ve denetim düzeni bu depoda da kurulur |

> **Sınır:** Yalnızca Masaüstü klasörünü görebildim. Diğer açık Claude veya Codex oturumlarının içeriğini göremiyorum; depolardaki devir notlarının var olduğunu gördüm ama içlerini okumadım. `pass.rtfd` ve `.env` dosyalarını açmadım.

