# 08 · Loopo şablonunun eşlenmesi

Loopo, Ingot UI'ın analitik pano tasarım sistemi: React kodu ve Figma kütüphanesi birlikte geliyor, yazı tipi Geist, vurgu rengi #fd4b23, yalnızca açık tema. Analitik, rapor, rol ve izin, entegrasyon, otomasyon ve kimlik ekranları hazır; bu ekranlar admin ihtiyaçlarımızla neredeyse bire bir örtüşüyor.

| Admin ekranımız | Loopo karşılığı | İçerik |
|---|---|---|
| Genel bakış | Overview | KPI şeridi: aktif kullanıcı, oluşturulan görev, run sayısı, onay oranı, LLM maliyeti |
| Kullanım analitiği | Analytics, Audience | Kohort ızgarası, tutunma, özellik kullanımı, platform dağılımı |
| Agent performansı | Performance | Başarı oranı, ortalama adım, süre, hata türleri, run başına maliyet |
| Gelir | Revenue | MRR, plan dağılımı, kayıp; agent kredisi tüketimi |
| Kullanıcılar | Subscribers | Tablo, arama, detay çekmecesi, askıya alma, taklit oturumu |
| Kullanıcı kesitleri | Segments | Kesit oluşturucu ile hedefli duyuru veya bayrak |
| Agent ve otomasyonlar | Automations | Yerleşik agent tanımları, yönergeler, araç politikası, sürümleme |
| E-posta şablonları | Campaigns, Content | Şablon düzenleme, önizleme, test gönderimi |
| Entegrasyonlar | Integrations | Sağlayıcı kartları, OAuth uygulama durumu, webhook sağlığı |
| Raporlar | Reports | Dışa aktarılabilir dönem raporları |
| Personel ve izinler | Roles & permissions | Admin rolleri: sahip, destek, salt okunur, finans |
| Sistem ayarları | General, Workspace settings | Planlar, kotalar, özellik bayrakları, model fiyat tablosu |
| Giriş | Sign in, Forgot password | Personel girişi; 2FA zorunlu |

> **Loopo için üç not.** (1) Sayfada koyu tema yok; kullanıcı uygulamasında koyu tema gerekiyorsa renk rollerini (page, surface, ink, muted, accent...) kendimiz türeteceğiz. (2) Şablon web odaklı, mobil ekran içermiyor; mobil için aynı belirteçlerle ayrı bileşen seti gerekecek. (3) Sayfada yazılım lisansı açıkça belirtilmemiş; ticari kullanımdan önce indirme koşullarını kontrol et. (4) Masaüstündeki Ingot UI rehberine göre agent konsolu ekranları için en yakın sistem Auton, ama Pro planda; Loopo ücretsiz olduğu için agent ekranlarını Loopo bileşenleriyle kendimiz kuruyoruz. Ayrıca Loopo'nun agent'lar için MCP sunucusu var, ekranları Claude Code veya Cursor ile iskeletlemek mümkün.

