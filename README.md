# LangGraph Akış Atlası

LangGraph'ın durum (state) odaklı ve döngüsel grafik yaklaşımını Türkçe, etkileşimli örneklerle anlatan statik bir rehber.

**Canlı site:** GitHub Pages dağıtımı tamamlandıktan sonra bu bağlantıdan açabilirsiniz:

https://ismntr.github.io/langgraph/

## İçerik

- Klasik DAG zincirleri ile döngüsel LangGraph akışlarının karşılaştırması
- Süper-adım simülatörü; checkpoint, insan onayı ve akış günlüğü
- State ve reducer laboratuvarı
- Çoklu ajan ve paralel dallanma topolojileri
- Mimari karar yardımcısı ve üretime çıkış kontrol listesi

## Yerel kullanım

`index.html` dosyasını bir tarayıcıda açabilir veya proje kökünde basit bir statik HTTP sunucusu çalıştırabilirsiniz. Sayfa için paket kurulumu ya da backend gerekmez.

Tailwind CSS ve yazı tipleri CDN üzerinden yüklenir; bu kaynaklar için internet bağlantısı gerekir.

## GitHub Pages ile yayınlama

Site, `.github/workflows/pages.yml` iş akışıyla GitHub Pages'e dağıtılır:

1. Depo ayarlarında **Settings → Pages → Build and deployment → Source** bölümünden **GitHub Actions** seçin.
2. `main` dalına gönderilen her değişiklik otomatik olarak yayınlanır. İş akışı **Actions** sekmesinden da elle çalıştırılabilir.

Dağıtım tamamlandığında site adresi:

https://ismntr.github.io/langgraph/
