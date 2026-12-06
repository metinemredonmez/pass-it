# 01 · Ne yapıyoruz

Dünya standardındaki yapılacaklar uygulamalarının çekirdek özelliklerini tek üründe topluyoruz ve üstüne bir şey ekliyoruz: **agent'lar görev alabilen aktörlerdir**. Kullanıcı bir görevi kendine atadığı gibi bir agent'a devredebilir; agent çalışır, takılırsa sorar, dış dünyaya etki eden her adımı onaya sunar. Görev tarafı Todoist/Things kadar hızlı ve sade, agent tarafı Linear kadar izlenebilir olmalı.


## Ürün ilkeleri

- **Yakalama 2 saniye sürer.** Her platformda tek kısayolla hızlı ekleme, doğal dil (Türkçe ve İngilizce).
- **Liste plan değildir.** Bugün görünümü ve sabah planı, uzun backlog'u günlük karara çevirir.
- **Devret ama sorumluluğu bırakma.** Görevin sahibi insandır; agent yalnızca vekildir.
- **Agent'ın her adımı kayıtlıdır.** Hangi aracı, hangi girdiyle çağırdığı ve ne ürettiği görünür.
- **Tek araç yüzeyi.** İç agent'lar, dış agent'lar (MCP) ve istemciler aynı API'yi kullanır.
- **Çevrimdışı çalışır.** Masaüstü ve mobil yerel veritabanıyla açılır, sonra senkronlar.

## Teslim edilecek yüzeyler

| Yüzey | Teknoloji | Kapsam | Faz |
|---|---|---|---|
| Web uygulaması | React + TypeScript (Vite), TanStack Query | Tüm kullanıcı özellikleri | F1 |
| Admin paneli | Next.js + Loopo bileşenleri, BFF (httpOnly çerez) | Kullanıcı, plan, agent, maliyet, denetim | F1 |
| Core API | NestJS 11 + Prisma + PostgreSQL + Redis | Tüm iş mantığı, OpenAPI 3.1 | F1 |
| AI servisi | Python FastAPI + worker | Agent çalıştırma, NLP ayrıştırma, MCP | F1 |
| Bildirim servisi | NestJS worker + BullMQ | E-posta, push, uygulama içi, webhook | F1 |
| Masaüstü | Tauri 2 (macOS, Windows, Linux) | Global hızlı ekleme, tepsi, yerel bildirim | F2 |
| Mobil | React Native (Expo) | iOS + Android, widget, paylaşım uzantısı | F3 |

