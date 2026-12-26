# bir şeyim var — Anadolu Üniversitesi Sürümü

> **Birinin ihtiyacı, diğerinin elinde olabilir!** (*Someone's need might be in someone else's hands!*)

**bir şeyim var**, yalnızca **Anadolu Üniversitesi** öğrencileri için tasarlanmış; fiziksel eşyaları güvenle **ödünç alma (`Ödünç`)**, **ücretli kiralama (`Kirala — ₺`)** ve **takas etme (`Takas`)** web uygulamasıdır.

---

## Öne Çıkan Özellikler

- **Özel Co-Branding:** Orijinal minimalist 2D çizgi-sanat `bir şeyim var` logosu (sırt çantası, açık laptop, tüten kahve fincanı) korunmuş; hemen yanında Anadolu Üniversitesi bordo **`aü`** amblemi başlıkta, giriş/kayıt ekranında ve altbilgide konumlandırılmıştır.
- **İridesan İnci & Orkide Tasarım Dili:** `#00B4CC`, `#6A32D6`, `#8B35E8`, `#E85BA5`, `#FF75B8`, `#C7A6FF`, `#E8924F`, `#2A1247`, `#FBF9FF` renk paleti, cam efektli kartlar, `Space Grotesk` + `Plus Jakarta Sans` tipografi ve %100 Türkçe arayüz.
- **Sadece Anadolu E-postası + Manuel "Ben robot değilim" Doğrulaması:**
  - Yalnızca `@anadolu.edu.tr` ve `@ogr.anadolu.edu.tr` adresleri kabul edilir.
  - E-posta OTP/doğrulama kodu gerektirmez; iki katmanlı **manuel insan doğrulaması** (`Ben robot değilim` + matematik/görsel karakter kodu) ile korunur.
  - Giriş/Kayıt sol paneli tek düz renk (`#2A1247`) üzerinde **Kitap ↔ Kulaklık yörünge takas animasyonu** içerir.
  - Fakülte/MYO listesinde **`Bilişim Teknolojileri MYO`** dahil tüm Anadolu Üniversitesi birimleri yer alır.
- **10 Ön-Kayıtlı Öğrenci Hesabı & Gerçek Görselli 18 İlan:** Tüm başlangıç ilanları gerçek fotoğraflarla (ve kırık görsel korumalı SVG yedeğiyle) gelir; yeni kayıtlar kalıcı olarak saklanır.
- **12 Kategori + Kadın / Erkek Kıyafet Ayrımı:** `Kıyafet – Kadın`, `Kıyafet – Erkek`, `Spor ve Outdoor` vb. kategorilerde `Tümü / Kadın / Erkek / Unisex` filtreleri.
- **Tam İlan Yönetimi (`Düzenle`, `Arşivle`, `Arşivden Çıkar`, `Sil`):** Her kullanıcı kendi ilanını arşivleyip genel aramadan/AI önerilerinden gizleyebilir veya kalıcı silebilir.
- **Takas Onayı El Sıkışma Animasyonu:** Bir `Takas` talebi onaylandığında anında iki elin sıkıştığı kutlama animasyonu (*"Takas Onaylandı! Anlaşma Sağlandı."*) oynatılır.
- **Herkese Açık Karşılıklı 5 Yıldızlı Değerlendirmeler:** Tamamlanan her Ödünç, Kiralama ve Takas işlemi sonrası iki taraf birbirine 1–5 yıldız ve yorum bırakır; tüm yorumlar platformdaki herkese açık görünür.
- **Google Maps Kampüs Haritası:** Engellenen OSM/Leaflet katmanları yerine Yunus Emre Kampüsü güvenli teslim noktalarına odaklı Google Haritalar entegrasyonu ve doğrudan *"Google Haritalar'da Aç"* bağlantıları.
- **AI Eşya Asistanı & Fotoğraftan Tanıma:** Yalnızca veritabanındaki **gerçek, aktif** ilanları önerir (uydurma ilan üretmez).
- **Rol Korumalı Admin Paneli & Gömülü Prisma/API Mimarisi:** Gerçek DB istatistikleri, kullanıcı/ilan/rapor/kategori yönetimi ve tam `schema.prisma` + REST API dokümantasyonu (`index.html` içinde gömülü).

---

## Hızlı Çalıştırma (Yerel)

Uygulama tek dosya (`index.html`) olarak sıfır kurulumla doğrudan çalışır:

1. `index.html` dosyasını çift tıklayarak veya yerel bir HTTP sunucusuyla açın:
   ```bash
   # Seçenek 1: Python
   python -m http.server 8080

   # Seçenek 2: Node.js (npx)
   npx serve .
   ```
2. Tarayıcınızda `http://localhost:8080` adresine gidin.

### Test İçin Hazır Demo Hesaplar
*(Giriş ekranında hızlı doldurma butonları mevcuttur; güvenlik gereği manuel **"Ben robot değilim"** kontrolünü tamamlamanız gerekir.)*

| Rol | E-posta | Şifre | Birim |
| --- | --- | --- | --- |
| Öğrenci | `zeynep.kaya@ogr.anadolu.edu.tr` | `Anadolu2026!` | Bilişim Teknolojileri MYO |
| Yönetici (ADMIN) | `admin@anadolu.edu.tr` | `Admin2026!` | Bilişim Teknolojileri MYO |
| Öğrenci | `emre.yilmaz@ogr.anadolu.edu.tr` | `Anadolu2026!` | İletişim Bilimleri Fakültesi |
| Öğrenci | `elif.demir@ogr.anadolu.edu.tr` | `Anadolu2026!` | Güzel Sanatlar Fakültesi |

> *İpucu:* `zeynep.kaya@ogr.anadolu.edu.tr` ile giriş yapıp **İşlemler** sayfasına girerek bekleyen `Takas` teklifini onaylayabilir ve **iki elin sıkışma kutlama animasyonunu** anında test edebilirsiniz!

---

## Ortam Değişkenleri (`.env.example`)

Canlı backend (Node.js/Express + PostgreSQL/Prisma + Socket.IO + Cloudinary + AI) bağlantısı için `.env.example` dosyasını sunucunuzda `.env` olarak kopyalayıp doldurun (**gerçek anahtarları asla frontend koduna veya Git/ZIP içine koymayın**):

- `DATABASE_URL`: PostgreSQL bağlantı adresi (Prisma için)
- `JWT_SECRET` & `HUMAN_CHECK_SECRET`: HttpOnly cookie JWT ve anti-bot token imzalama anahtarları
- `GOOGLE_MAPS_API_KEY`: Google Cloud Console'da yalnızca alan adınıza (HTTP referrer) kısıtlanmış Maps anahtarı
- `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`: Güvenli sunucu taraflı görsel yükleme
- `AI_API_KEY`: AI Eşya Asistanı ve Fotoğraftan Tanıma için sunucu taraflı API anahtarı

---

## Canlıya Yayınlama (Deployment) Rehberi

### 1. Statik / Tek-Dosya Yayınlama (Vercel, Netlify veya Cloudflare Pages)
- **Vercel:** Proje klasörünü GitHub'a yükleyip Vercel'de **Import Project** seçin (Framework: *Other*, Output Directory: `.`) — anında `https://<proje>.vercel.app` yayına alınır.
- **Netlify:** `index.html` dosyasını içeren klasörü [Netlify Drop](https://app.netlify.com/drop) üzerine sürükleyip bırakarak 30 saniyede canlı URL alabilirsiniz.
- **GitHub Pages:** Depo ayarlarından *Pages → Deploy from branch (`main` / root)* seçin.

### 2. Tam Canlı Backend & PostgreSQL Bağlantısı (Render / Railway / Neon / Supabase)
1. PostgreSQL veritabanı oluşturun (Neon, Supabase veya Railway) ve `DATABASE_URL` değerini ayarlayın.
2. `index.html` içindeki `<script id="prisma-schema-doc">` şemasını `backend/prisma/schema.prisma` olarak kaydedip `npx prisma migrate deploy` çalıştırın.
3. Express.js + Socket.IO API sunucusunu Render veya Railway üzerinde `.env` değişkenleriyle yayınlayın.
4. `index.html` başındaki `window.APP_CONFIG.API_BASE_URL` ve `SOCKET_URL` alanlarını canlı backend URL'nizle güncelleyin.
