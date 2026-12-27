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
