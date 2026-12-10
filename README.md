# Tüketici Launcher

Qt 6 ve C++ ile yazılmış Minecraft Java Edition launcher'ı. Koyu tema, modern arayüz, Horizon 26.3 Rust istemcisi desteği.

## Kurulum

Releases bölümünden `TuketiciLauncher-Setup-v1.1.exe` dosyasını indirip çalıştır. Başka bir şey kurman gerekmez.

## Özellikler

- Minecraft sürüm manifesti, vanilla kurulum ve Fabric, Forge, NeoForge, Quilt profili kurulumu
- Minecraft sürümünün gerektirdiği Java yoksa resmi Eclipse Temurin/Adoptium API'sinden HTTPS üzerinden indirme ve SHA-256 doğrulaması
- Birden fazla çevrimdışı ve Microsoft hesabı arasında geçiş; Microsoft tokenları Windows'ta DPAPI ile saklama
- Çevrimdışı profil, sürüm ve oyun profili seçimi; profil oluşturma, kopyalama, yeniden adlandırma, silme, içe ve ZIP olarak dışa aktarma
- Modrinth ve CurseForge arama/indirme; mod kartlarında görsel önizleme, proje galerisi; Modrinth ve CurseForge modpack kurulumu
- Mod, resource pack, shader, data pack ve dünya indirme; kurulu modları etkinleştirme, devre dışı bırakma ve silme
- Skin indirme, yerel PNG uygulama, Microsoft hesabına skin yükleme
- Sunucu durum sorgusu, Minecraft ekran görüntüsü galerisi, performans ayarları ve launcher/oyun logları
- Horizon Minecraft Java 26.3 Rust istemcisini resmî GitHub Nightly arşivinden doğrudan indirme, SHA-256 karşılaştırması, kendi Minecraft kurulumundan kaynak hazırlama ve istemciyi başlatma (Horizon Launcher kurulmaz)
- Horizon Rust mod kataloğu: `.hmod` içerik paketlerini ve `.hnmod` yerel Rust kodu paketlerini yükleme; yayımlayıcı Minisign imzasını kontrol etme ve onaydan sonra ayrı Rust istemcisi derleme
- RAM ve Java seçimi; GC seçenekleri, yüksek öncelik ve GPU tercihi

## Güvenlik

Tüm web istekleri ve dosya indirmeleri HTTPS kullanır; HTTP bağlantıları ve HTTPS'ten HTTP'ye yönlendirmeler reddedilir. CurseForge API için Ayarlar sayfasına kendi API anahtarını eklemen gerekir.

`.HNMOD` sandbox içinde çalışmaz: Rust kodu derleme sırasında ve oyun sırasında kullanıcı hesabının izinleriyle çalışır. Her derlemeden önce mod kimlikleri ve bu risk gösterilir.

Arka plan görseli kullanmak istersen `background.jpg` dosyasını uygulamanın yanına koy.

## Kaynak koddan derleme

### Bilgisayara derleme araçları kurmadan (GitHub Actions)

1. Depoyu kendi GitHub hesabına fork et veya kaynak kodunu kendi depona yükle.
2. GitHub deposunda **Actions** sekmesini aç.
3. **Build Windows x64** iş akışını seçip **Run workflow** düğmesine bas. `main` veya `master` dalını seç.
4. İşlem tamamlanınca çalışmanın **Artifacts** bölümünden `TuketiciLauncher-Windows-x64` paketini indir.
5. Paket içinde taşınabilir Windows klasörü ve Inno Setup kurulum dosyası bulunur.

İş akışı Windows 2022 üzerinde Qt 6.8.3 ve MSVC 2022 x64 ile derler. Derleme araçları GitHub'ın geçici sanal makinesine kurulur; kendi bilgisayarına Qt, Visual Studio veya CMake kurman gerekmez.

### Yerel derleme

- CMake 3.21 veya üstü
- C++17 destekli derleyici (Windows için Visual Studio 2022 C++ iş yükü)
- Qt 6.5 veya üstü: Widgets, Network ve Concurrent bileşenleri

```powershell
cmake -S . -B build -DCMAKE_PREFIX_PATH="C:/Qt/6.x.x/msvc2022_64"
cmake --build build --config Release
```

## 1.1 kaynak değişiklikleri

- Minecraft 26.3 için Java 25 runtime yeterlidir; JDK (javac) yalnızca Horizon kaynak hazırlama işlemi için istenir.
- İlk sürüm kurulumunda sürüm JSON'u, istemci JAR'ı, kütüphaneler ve asset index ayrı ayrı doğrulanır; yarım/bozuk dosyalar yeniden indirilir.
- Asset indirmeleri yinelenen SHA-1 nesnelerini tek kez kuyruğa alır ve paralel indirme kullanır.
- Horizon hazırlığına `--version-json`, `--client-jar`, `--libraries-dir` ve `--assets-dir` açıkça verilir. Bu seçenekler Horizon'un Launcher Preparation belgesinde tanımlıdır.
- Windows kurulum dosyası artık geliştirici bilgisayarına özel mutlak yollar kullanmaz.

## Lisans

MIT — detaylar için [LICENSE](LICENSE) dosyasına bak.

Horizon 26.3 Rust istemcisi [horizon-rust/horizon](https://github.com/horizon-rust/horizon) projesidir, MIT lisansıyla dağıtılmaktadır.  
Minecraft, Mojang Synergies AB'nin ticari markasıdır. Bu proje Mojang veya Microsoft ile ilişkili değildir.
