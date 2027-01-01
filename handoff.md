# guvenkasap — Teknik devir ve iş planı

27 Aralık 2026 · İncelemeye hazır · [İncelenen main sürümü](https://github.com/suleyman2180/guvenkasap/commit/1f84fbec4db3354bb1fc41eb8253ee1ab538fbd8) · Çalışma dalı `handoff/repo-review-20261227-7750`

## Mevcut durum ve kanıtlar

Repo, `_next/` parçaları ve sayfa başına `index.html` içeren bir Next.js yayın çıktısı görünümünde. Kökte `package.json` bulunamadı. `README.md` kurulum açıklamıyor. `robots.txt` ve `sitemap.xml` yayın yolunu `/guvenkasap` olarak tanımlıyor. `randevu-al/index.html` göreli CSS, telefon ve WhatsApp bağlantıları kullanıyor.

## İlk adım

`git ls-files '*package.json' 'next.config.*'` ile kaynak proje konumunu araştır. Bulunamazsa son yayını üreten kaynağı ve sürümü yayın sorumlusundan doğrula. Üretilmiş parçaları elle düzenlemek sonraki derlemede değişikliği kaybettirebilir.

## Öncelikli işler ve kabul ölçütleri

- [ ] **P1 — Tekrarlanabilir yayın** Kaynak konumunu, Node sürümünü, paket kilidini, derleme komutunu ve alt dizin ayarını kaydet. Temiz derleme aynı yedi site haritası yolunu ve ihtiyaç duyulan statik dosyaları üretmeli.

- [ ] **P2 — Alt dizin yönlendirmeleri** `/guvenkasap/randevu-al` ve sonu eğik çizgili adresi doğrudan açıp yenile. İkisi de doğru sayfaya ulaşmalı. `_next` dosyaları, menü ve ana sayfaya dönüş hatasız çalışmalı.

- [ ] **P3 — İletişim ve medya** Hisse fiyatı ile özel işlem sayfalarından randevuya geç. Telefon ve WhatsApp hedeflerinin onaylı işletme bilgileriyle eşleştiğini mesaj göndermeden kontrol et. Yavaş bağlantıda video yüklenmeden iletişim düğmeleri kullanılabilmeli.

## Doğrulama ve teslim

`sitemap.xml` içindeki yedi adresi önizleme ortamına eşle. Her biri için son URL, HTTP sonucu ve eksik kaynakları kaydet. Bilinmeyen bir yolun 404 verdiğini ve önceki yayın paketine geri dönülebildiğini doğrula.

Bu devirde yalnızca belge değişti. Bulgular seçili dosyaların statik incelemesine dayanıyor. Çalışma zamanı testleri yapılmadı. İşleri kapatırken denenen sürümü, ortamı ve beklenen sonuçla gerçekleşen sonucu kaydet.

## 1 Ocak 2027 — Yayın ve devir durumu

- 31 Aralık'ta sahibin ayrı açık onayıyla [PR #1](https://github.com/suleyman2180/guvenkasap/pull/1) main dalına alındı. İncelenen güncel main: [37eb703](https://github.com/suleyman2180/guvenkasap/commit/37eb703d41ee073097f317e3a980fbad5ee15ef2). Bu devir dalı ayrı, eski yayın paketine dayanan belge dalıdır; eski paketi main'e yeniden yüklemeyin.
- Main'deki yedi gerçek sayfanın HTML'inde iki telefon (0534 354 69 68 ve 0532 130 85 99), mustafagencaykasap@gmail.com ve 08.00–20.00 çalışma saati 1 Ocak'ta tekrar kontrol edildi; hepsi mevcut. Önceki onaylı doğrulamada 488 statik kontrol ve masaüstü/mobil örnek gezinme yapılmıştı. Bu oturumda yalnız devir dosyası güncellendi.
- P1 hâlâ engelli: gönderilen paket Next.js derlenmiş çıktısı; güncel main'de düzenlenebilir özgün kaynak, `package.json` veya `next.config` yok. Tam kaynak proje bulunmadan temiz derleme veya derlenmiş dosyaya el ile yama yapılmayacak.
- P2/P3: önceki sentetik alt dizin ve gezinme kontrolleri tamamlandı; işletmenin canlı cPanel sitesindeki sürüm, bağlantı ve gerçek randevu/WhatsApp işlemleri doğrulanmadı. İletişim bilgileri bu main için onaylı; mevcut canlı yayını değiştirmeden önce kaynağı ve hedefi teyit edin.
