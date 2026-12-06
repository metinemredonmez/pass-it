# 03 · Tam özellik listesi ve fazlar

F1 = ilk yayın (web + admin + backend), F2 = masaüstü ve entegrasyonlar, F3 = mobil ve ekip derinliği.


## Yakalama

| Özellik | Açıklama | Faz |
|---|---|---|
| Hızlı ekleme (doğal dil) | Tarih, saat, tekrar, öncelik, #proje, @etiket, +kişi ayrıştırma; TR ve EN | F1 |
| Gelen kutusu | Sınıflandırılmamış her şey buraya düşer; toplu işleme modu | F1 |
| E-postadan görev | Kullanıcıya özel adres; iletilen e-posta göreve dönüşür, ekler taşınır | F1 |
| Sesle ekleme | Konuşma metne çevrilir, agent birden çok göreve böler | F2 |
| Global kısayol / paylaşım | Masaüstünde her yerden hızlı ekleme; mobilde paylaşım uzantısı | F2 / F3 |
| Tarayıcı uzantısı | Sayfayı veya seçili metni görev olarak ekle | F2 |


## Düzenleme

| Özellik | Açıklama | Faz |
|---|---|---|
| Alan > Proje > Başlık > Görev > Alt görev | Sınırsız alt görev derinliği yerine 2 seviye; kontrol listesi ayrı | F1 |
| Öncelik, etiket, özel alan | P1-P4; proje bazlı metin, sayı, seçim, tarih alanları | F1 |
| Başlangıç ve son tarih | Ne zaman başlarım ile ne zaman biter ayrı tutulur | F1 |
| Tekrar | RRULE tabanlı; tamamlanınca yeniden oluştur veya sabit takvim | F1 |
| Bağımlılık | Engelliyor / engelleniyor ilişkisi; engelli görev Bugün'e düşmez | F2 |
| Şablonlar | Proje ve görev şablonu; agent şablondan plan çıkarabilir | F2 |
| Yorum, ek, etkinlik geçmişi | Markdown yorum, dosya eki (S3), her alan değişikliği kayıtlı | F1 |


## Görünümler

| Özellik | Açıklama | Faz |
|---|---|---|
| Bugün, Yaklaşan, Herhangi Bir Zaman, Bir Gün | Things modeli; sürükle bırak ile yeniden planlama | F1 |
| Liste ve pano (Kanban) | Proje bazında görünüm seçimi, gruplama ve sıralama | F1 |
| Takvim | Hafta/ay; Google ve Outlook takvimi salt okunur katman (F1), çift yönlü (F2) | F1 / F2 |
| Eisenhower matrisi | Önem ve aciliyete göre dört bölme | F2 |
| Kayıtlı filtreler | Sorgu dili: `bugün & p1 & !@bekliyor` | F1 |
| Arama ve komut paleti | Tam metin arama, ⌘K ile her eylem, tam klavye kısayol seti | F1 |
| Zaman çizelgesi | Proje bazlı Gantt benzeri görünüm | F3 |


## Planlama ve odak

| Özellik | Açıklama | Faz |
|---|---|---|
| Sabah planı | Agent günü önerir: geciken, bugünkü, takvim boşlukları; kullanıcı onaylar | F1 |
| Akşam kapanışı | Tamamlananlar, ertelenenler, yarına taşıma | F1 |
| Zaman bloklama | Görevi takvime sürükle; süre tahmini | F2 |
| Odak zamanlayıcı | Pomodoro; görev bazlı geçen süre | F2 |
| Haftalık değerlendirme | Agent özet çıkarır, bayat görevleri işaretler | F2 |
| Alışkanlıklar | Seri takibi olan tekrarlı kayıtlar | F3 |


## Agent'lar

| Özellik | Açıklama | Faz |
|---|---|---|
| Göreve agent devretme | Atanan insan kalır, delegate agent olur; yorumda @agent ile de çağrılır | F1 |
| Çalışma akışı (run) | Adım adım canlı izleme, durdurma, yeniden çalıştırma | F1 |
| Onay kuyruğu | Dış etkili adımlar için önizleme, onay/ret, düzenleyip onaylama | F1 |
| Yerleşik agent'lar | Planlayıcı, Araştırmacı, Taslakçı, Gelen Kutusu Ayıklayıcı | F1 |
| Özel agent tanımı | Yönerge, araç izinleri, model, bütçe; proje bazlı yönerge dosyası | F2 |
| Zamanlanmış ve tetikli agent | Her sabah, her yeni e-posta görevinde, etiket eklenince | F2 |
| MCP sunucusu | Dış agent'lar (Claude, Cursor vb.) OAuth ile bağlanır | F1 |
| Dış MCP araçları | Kullanıcı kendi MCP sunucularını agent'lara araç olarak ekler | F2 |


## İşbirliği

| Özellik | Açıklama | Faz |
|---|---|---|
| Paylaşılan proje | Davet, atama, yorumda @mention | F1 |
| Çalışma alanı ve roller | Sahip, yönetici, üye, misafir; proje bazlı izin | F2 |
| Etkinlik akışı | Kim (insan veya agent) neyi değiştirdi | F1 |


## Platform

| Özellik | Açıklama | Faz |
|---|---|---|
| Çevrimdışı ve senkron | İstemcide yerel veritabanı, sunucuda sıralı değişiklik günlüğü | F1 web / F2-F3 |
| İçe aktarma | Todoist, TickTick, Things, CSV | F1 |
| Dışa aktarma ve API anahtarları | JSON/CSV; kişisel erişim belirteci, webhook | F1 |
| Abonelik | Ücretsiz / Pro / Ekip; agent kredisi kotası | F2 |

