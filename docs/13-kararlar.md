# 13 · Onayını bekleyen noktalar

| Konu | Önerim | Alternatif |
|---|---|---|
| Ticket platformuyla ilişki | Ayrı ürün; iş emri ile görev API ve webhook üzerinden bağlanır, kimlik ortak | Tek ürün: görev motoru ticket platformunun çekirdeği olur |
| Backend | NestJS + Prisma (MAEYJA ile aynı; Swagger yerleşik) | Fastify (Atlas gibi) veya Drizzle |
| Ödeme | iyzico (mevcut entegrasyon) + mağaza içi satın alma mobilde | Stripe |
| AI servisi | Ayrı Python servisi | core-api içinde TypeScript; tek dil ama zayıf ekosistem |
| Model sağlayıcı | Soyutlanmış; varsayılan bulut model, isteğe bağlı kendi barındırdığın çıkarım API'si | Tek sağlayıcıya bağlanmak |
| Kullanıcı uygulaması teması | Loopo belirteçleri + bizim türettiğimiz koyu tema | Ayrı bir tasarım sistemi |
| Masaüstü | Tauri 2 (küçük paket, Rust çekirdek) | Electron |
| Mobil | React Native (Expo), F3'te | Flutter veya native |
| Hedef kitle | Önce birey ve küçük ekip | Kurumsal (SSO, SCIM) öne çekilir |
| Gelir modeli | Ücretsiz + Pro; agent kullanımı kredi ile | Yalnızca abonelik |

