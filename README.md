# MSB Akademi – Sınav ve Değerlendirme Merkezi Demo v1

Bu repo, MSB Akademi portalından bağımsız çalışan sınav modülü prototipidir.

## Demo özellikleri
- Demo rol seçimi (yönetici/eğitmen/personel; gerçek yetkilendirme değildir)
- Çoktan seçmeli soru havuzu, kategori ve zorluk
- Sınav oluşturma ve yayında/pasif durumu
- Süreli sınav ve otomatik puanlama
- Sonuç listesi ve istatistikler
- Tarayıcı localStorage alanında demo verisi saklama

## Yayınlama
GitHub Pages için Settings → Pages bölümünde Deploy from a branch, branch `main`, klasör `/(root)` seçilebilir. Repository'deki Pages workflow'u da otomatik dağıtımı yapılandırır.

## Güvenlik sınırı
Bu sürüm yalnızca arayüz/iş akışı demosudur. Gerçek kimlik doğrulama, sunucu tarafı rol kontrolü, merkezi veri tabanı, denetim kaydı veya güvenli cevap anahtarı koruması bulunmaz. Gerçek personel, kişisel, gizli veya operasyonel veri girmeyin. Kurum içi üretim sürümü için onaylı altyapıda güvenli backend, kimlik doğrulama, yetkilendirme, denetim kayıtları, yedekleme ve veri yönetimi gerekir. Örnek sorular resmî talimat değildir.
