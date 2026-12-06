# 10 · Baştan tasarlanan kontroller

- **Kimlik:** şifresiz giriş, passkey, TOTP; kısa ömürlü erişim belirteci + döndürülen yenileme belirteci; cihaz oturumu iptali.
- **Yetki:** her sorguda workspace kapsamı; PostgreSQL satır düzeyi güvenlik ikinci savunma hattı; IDOR testleri CI'da.
- **Agent güvenliği:** araç çıktıları ve e-posta/web içeriği veri sayılır, talimat değil; dış etkili her araç onaylı; agent'ın belirteci yalnızca devredilen görevin çalışma alanıyla sınırlı; run başına bütçe tavanı.
- **MCP:** OAuth 2.1 + PKCE, ince taneli kapsamlar (tasks:read, tasks:write, agents:run), istemci bazlı iptal.
- **Sırlar:** OAuth belirteçleri zarf şifrelemeyle saklanır; API anahtarları yalnızca hash olarak.
- **Girdi yüzeyi:** gelen e-posta ve webhook imza doğrulaması, ek tarama, SSRF korumalı URL getirme, oran sınırlama.
- **Admin:** ayrı alan adı, zorunlu 2FA, taklit oturumu süreli ve kullanıcıya görünür, değiştirilemez denetim günlüğü.
- **Süreç:** her fazın sonunda mevcut `guvenlik` skill'i (red-team kataloğu, OWASP ASVS 5.0.0) ve bağımsız Codex denetim turu; P0 bulgular kapanmadan yayın yok.
- **Uyum:** KVKK ve GDPR için veri dışa aktarma ve silme uçları, açık rıza kaydı, LLM sağlayıcısına giden veride eğitim kapalı.
