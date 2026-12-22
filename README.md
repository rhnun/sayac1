# Sayaç

Odaklanma ve verimli çalışma için tasarlanmış, harici kütüphane bağımlılığı olmayan, **PWA (indirilebilir Web App)** destekli modern çalışma zamanlayıcısı.

**Canlı Uygulama:** https://rhnun.github.io/sayac

## Özellikler

- **3 Çalışma Modu**
  - **Zamanlayıcı:** Hızlı süre seçimi (`10–120 dk`), özel süre girişi ve çalışırken canlı `+5 dk` uzatma.
  - **Pomodoro:** Özelleştirilebilir odak / kısa mola / uzun mola döngüsü, 4 tur takip çubuğu ve isteğe bağlı otomatik geçiş.
  - **Kronometre:** Süre sınırı olmadan çalışma takibi ve oturum kaydetme.
- **Zaman Kaymasız Motor:** `Date.now()` tabanlı hedef zaman hesabı sayesinde arka plan sekmelerinde veya ekran uyku modunda süre şaşmaz.
- **Doğa Ambiyansı & Uyarı Sesleri:** Gerçek doğa kayıtlarıyla **Orman**, **Deniz** ve **Yağmur** ambiyans sesleri; 4 farklı alarm tonu, ses seviyesi kontrolü ve son 10 saniye tik seçeneği.
- **Ders / Konu Etiketi:** İsteğe bağlı açılabilen checkbox + metin kutusuyla oturumları etiketleme ve geçmişte takip etme.
- **Günlük Hedef & İstatistikler:** Günlük çalışma hedefi, tamamlanan oturum sayısı, gün serisi (streak), `localStorage` kalıcılığı ve **CSV dışa aktarma**.
- **Odak (Zen) Modu & Tema:** Dikkat dağıtmayan tam ekran görünüm, koyu/açık lacivert-mavi tema, canlı sekme başlığı, tarayıcı bildirimleri ve `Screen Wake Lock`.
- **Mobil Uyumlu & İndirilebilir Web App (PWA):** Telefon veya bilgisayara uygulama olarak kurulabilir, ses dosyalarıyla birlikte çevrimdışı (offline) çalışır.

## Klavye Kısayolları

| Tuş | İşlev |
| --- | --- |
| `Space` | Başlat / Duraklat / Alarmı Kapat |
| `R` | Sıfırla |
| `F` | Odak (Zen) Modu |
| `M` | Sesi Aç / Kapat |
| `Esc` | Odak Modundan Çık / Pencereyi Kapat |

## GitHub Pages ile Yayınlama

1. Bu klasördeki tüm dosyaları GitHub reposuna yükleyin.
2. Repo ayarlarından **Settings → Pages** bölümüne gidin.
3. **Build and deployment → Source** olarak **Deploy from a branch** seçin, dalı `main` ve klasörü `/ (root)` olarak kaydedin.
4. Uygulamanız https://rhnun.github.io/sayac adresinde yayına alınacaktır.

## Uygulama Olarak Yükleme (PWA)

- **Chrome / Edge (Masaüstü & Android):** Üst çubuktaki **⬇ Yükle** butonuna veya tarayıcı adres çubuğundaki yükleme simgesine tıklayın.
- **Safari (iPhone / iPad):** Alt menüdeki **Paylaş** simgesine dokunup **Ana Ekrana Ekle** seçeneğini seçin.

## Proje Yapısı

```text
sayac/
├── index.html              # Ana uygulama (HTML, CSS, JS)
├── manifest.webmanifest    # PWA manifest dosyası
├── sw.js                   # Çevrimdışı önbellekleme (Service Worker)
├── .nojekyll               # GitHub Pages statik yayın ayarı
├── audio/
│   ├── forest.mp3          # Orman ambiyansı
│   ├── ocean.mp3           # Deniz dalgaları ambiyansı
│   └── rain.mp3            # Yağmur ambiyansı
└── icons/
    ├── icon-192.png
    ├── icon-512.png
    └── icon-maskable-512.png
```

## Ses Kaynakları

Doğa ambiyans sesleri [Wikimedia Commons](https://commons.wikimedia.org/) üzerinden alınan açık lisanslı saha kayıtlarıdır (`Gentle breeze and birds singing`, `Oceanwavescrushing`, `Sound of light rainfall`).
