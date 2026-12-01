# Villa Rental Platform — Geliştirme ve Denetim Listesi

Bu dosya önceki proje ön incelemesinin tamamını takip etmek için oluşturulmuştur. README beyanları kaynak kod testi değildir. Aşağıdaki kutular doğrulama veya geliştirme ve test tamamlandığında işaretlenir. Mevcut özellikler yeniden yazılmadan önce kodda doğrulanır. Her adım ayrı PR, CI ve uygun çalışma zamanı testi ile tamamlanır; bu dosya aynı PR içinde güncellenir.

## 0. Mevcut özelliklerin doğrulanması
- [ ] Kurulum sihirbazı, tekli/çoklu satıcı modu
- [ ] Villa CRUD, rezervasyon, sezonluk fiyat, minimum konaklama
- [ ] iyzico, PayTR, manuel havale/EFT
- [ ] Komisyon, manuel hakediş, finansal kayıtlar
- [ ] Airbnb/Booking.com iCal
- [ ] Mesajlaşma, SMS, e-posta, favoriler, değerlendirmeler
- [ ] Çoklu dil, CMS, SEO alanları, tema ve tipografi
- [ ] 36 demo ilan ve medya
- [ ] Kaynak kodun tamamını, canlı ortamı ve test kapsamını denetle

## 1. P0 — Güvenlik ve rezervasyon/ödeme doğruluğu
Bunlar doğrulanmış bug değil, test edilecek risklerdir.
- [ ] Eş zamanlı iki müşterinin aynı villayı rezervasyonu
- [ ] Ödeme sırasında rezervasyon süresinin dolması
- [ ] Tekrarlanan ödeme callback'leri ve idempotency
- [ ] Ödeme alındığı halde rezervasyon oluşmaması
- [ ] Satıcılar arası veri izolasyonu ve yetkisiz erişim
- [ ] Tekrarlanan/çift iade
- [ ] Kurulum sonrası installer erişimi
- [ ] Config ve log dosyalarının dış erişime kapatılması
- [ ] iyzico ve PayTR gerçek tarayıcı uçtan uca sandbox testleri ve üretim doğrulaması
- [ ] Güvenlik incelemesi (CSRF, XSS, SQL injection, oturum, dosya yükleme, CSP, rate limiting)
- [ ] PHPUnit ve Playwright ile iş mantığı ve regresyon testleri; CI kapsamını genişlet

## 2. P1/P2 — Diğer olası bug senaryoları
- [ ] iCal tarih çakışmaları (P1)
- [ ] Başarısız migration sonrası açılış (P1)
- [ ] Sezon geçişlerinde fiyat hesaplama (P1)
- [ ] İptal edilen rezervasyonun takvim blokları (P1)
- [ ] Satıcı komisyon hesabı (P1)
- [ ] Villa silmenin eski rezervasyonlara etkisi (P1)
- [ ] Alt klasör kurulumunda URL'ler (P1)
- [ ] Mobil arayüz taşmaları (P2)

## 3. Rezervasyon ve fiyatlandırma
- [ ] Kapora ve kalan ödeme
- [ ] Hasar depozitosu ve iadesi
- [ ] Özelleştirilebilir iptal politikaları
- [ ] Ön rezervasyon ve otomatik süre aşımı
- [ ] Temizlik ücreti
- [ ] Ek misafir ücreti
- [ ] Kupon ve indirim kodları
- [ ] Son dakika indirimi
- [ ] Erken rezervasyon indirimi
- [ ] Uzun konaklama indirimi
- [ ] Tarih değiştirme talebi
- [ ] Bekleme listesi
- [ ] Opsiyonlu rezervasyon
- [ ] Ek hizmet satışı
- [ ] PayTR ve havale iade iş akışları
- [ ] Otomatik banka ekstresi eşleştirme (uygun entegrasyon varsa)
- [ ] Gerçek zamanlı kanal senkronizasyonu (yetkili API erişimine bağlı)

## 4. Yönetim paneli
- [ ] Modül ve işlem bazlı rol/yetki editörü
- [ ] Toplu villa düzenleme
- [ ] Toplu sezon ve fiyat güncelleme
- [ ] Sürükle bırak rezervasyon takvimi
- [ ] Gelir, gider, kârlılık raporları
- [ ] Excel/CSV içe ve dışa aktarma
- [ ] Yönetici işlem geçmişi
- [ ] Sistem sağlık kontrolü
- [ ] Otomatik veritabanı yedekleme ve geri yükleme
- [ ] İki faktörlü kimlik doğrulama
- [ ] Demo veri yükleme, sıfırlama ve temizleme merkezi

## 5. Satıcı paneli
- [ ] Satıcı mağaza sayfası
- [ ] Kimlik ve belge doğrulama
- [ ] Satıcı sözleşmeleri
- [ ] Villa yayınlama onayı
- [ ] Satıcı performans raporları
- [ ] Doluluk oranı analizi
- [ ] Komisyon ve hakediş ekstresi
- [ ] Otomatik satıcı ödemeleri (sağlayıcı desteğine bağlı)
- [ ] Satıcı abonelik paketleri
- [ ] Ücretli öne çıkarılan ilanlar
- [ ] Satıcı personeli ve yetkilendirme

## 6. Villa detayları ve müşteri deneyimi
- [ ] Anlık fiyat dökümü: tarih, misafir, gecelik ücret, temizlik, depozito, toplam
- [ ] Oda bazında yatak düzeni
- [ ] Havuz ölçüsü, derinliği, ısıtma, korunaklılık, çocuk havuzu
- [ ] Erişilebilirlik bilgileri
- [ ] Plaj, havalimanı, market, restoran, hastane ve merkez mesafeleri
- [ ] Günlük fiyatlı müsaitlik takvimi ve minimum konaklama gösterimi
- [ ] Üyeliksiz rezervasyon
- [ ] WhatsApp iletişim entegrasyonu
- [ ] Villa karşılaştırma
- [ ] PDF rezervasyon belgesi
- [ ] PDF kiralama sözleşmesi
- [ ] Online check-in
- [ ] Rezervasyon iptal ve değişiklik talepleri
- [ ] Harita üzerinden arama
- [ ] Benzer villa önerileri
- [ ] Müsait villa bulma sihirbazı
- [ ] Arama, filtreler ve mobil kullanım iyileştirmeleri

## 7. SEO ve pazarlama
- [ ] XML sitemap
- [ ] Dinamik robots.txt
- [ ] Canonical URL
- [ ] VacationRental Schema.org
- [ ] Breadcrumb yapılandırılmış verisi
- [ ] Bölge bazlı SEO açılış sayfaları (Kalkan, Fethiye, Kaş vb.)
- [ ] 301 yönlendirme yöneticisi
- [ ] Sayfa bazlı SEO puanlama
- [ ] Open Graph
- [ ] Blog yönetimi
- [ ] Google Analytics 4
- [ ] Google Tag Manager
- [ ] Meta Pixel
- [ ] Terk edilmiş rezervasyon takibi

## 8. Türkiye pazarı ve uluslararası kullanım
- [ ] Turizm amaçlı kiralama izin belgesi numarası ve belge yönetimi
- [ ] TÜRSAB belge bilgileri
- [ ] KVKK ve çerez onayı
- [ ] Kimlik bildirim süreçlerine uygun veri altyapısı
- [ ] E-Fatura/E-Arşiv entegrasyon altyapısı
- [ ] Dijital kiralama sözleşmeleri
- [ ] TRY, EUR, USD, GBP çoklu para birimi
- [ ] TCMB döviz kuru entegrasyonu
- [ ] Türkçe, İngilizce, Almanca, Rusça; tüm arayüz çevirilerinin tamamlanması

## 9. Teknik kalite ve ticari ürün hazırlığı
- [ ] WebP/AVIF ve thumbnail üretimi
- [ ] Lazy loading ve önbellekleme
- [ ] Veritabanı sorgu analizi ve indeks denetimi
- [ ] Modüler servis/repository mimarisi ve kod kalitesi
- [ ] REST API ve OpenAPI dokümantasyonu
- [ ] Merkezi hata ve işlem logları
- [ ] Dağıtım, migration kontrolü ve rollback
- [ ] Ayrıntılı güncel özellik envanteri
- [ ] Lisanslama
- [ ] Ürün güncelleme süreçleri
- [ ] Demo ve kurulum/kullanım dokümantasyonu

## Uygulama sırası
1. Kaynak kod denetimi ve P0 güvenlik/ödeme/rezervasyon testleri.
2. P1/P2 bug doğrulama ve rezervasyon motoru.
3. Yönetim ve satıcı paneli.
4. Villa detayları, müşteri deneyimi.
5. SEO, pazarlama ve Türkiye pazarı.
6. Teknik kalite ve ticari ürün hazırlığı.

## Durum kaydı
- Başlangıç: Ön inceleme README üzerinden yapıldı; kaynak kodun tamamı ve canlı ortam doğrulanmadı.
- Tamamlanan maddelerde PR/commit, test sonucu ve varsa kalan kısıtlar kaydedilir.
- Harici sağlayıcı erişimi veya gerçek ortam testi gerektiren maddeler doğrulanmadan tamamlandı sayılmaz.
