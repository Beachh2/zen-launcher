![Zen Launcher](img/zen-launcher-cover.jpg)

[English](README.md) · **Türkçe**

Zen Launcher, Minecraft: Java Edition sürümlerini, modlarını, dünyalarını, sunucularını ve skinlerini tek bir uygulamada toplar. Windows ve Linux'ta çalışır. Rust ve Tauri ile yazıldı.

[Site](https://zenlauncher.net) · [Gizlilik](https://zenlauncher.net/gizlilik) · [Sorun bildir](../../issues/new/choose)

## İndir

| Sistem | Dosya |
| --- | --- |
| Windows 10 ve 11 | `Zen_…_x64-setup.exe` |
| Linux, çoğu dağıtım | `Zen_…_amd64.AppImage` |
| Ubuntu, Debian, Mint | `Zen_…_amd64.deb` |

**[Son sürümü indir](../../releases/latest)**. Yeni sürüm çıkınca Zen haber verir, sen onaylayınca kendini günceller.

### Windows mavi bir SmartScreen uyarısı gösteriyor

Kurulum dosyasının henüz ücretli bir kod imzası sertifikası yok, bu yüzden Windows yayıncıyı tanımıyor. Dosyayı bu sayfadan indirdiysen ve devam etmek istiyorsan **Ek bilgi**'ye, sonra **Yine de çalıştır**'a bas.

<img src="img/smartscreen.webp" width="400" alt="Windows SmartScreen uyarısı, Yine de çalıştır düğmesi işaretli">

Bunu yapmak istemiyorsan Zen'i [Microsoft Store](https://apps.microsoft.com/detail/9N3JKF240DD6)'dan kur, orada bu uyarı çıkmaz.

### Linux'ta AppImage'ı açmak

Dosyaya sağ tıkla, **Özellikler**'den program olarak çalışmasına izin ver, sonra çift tıkla. Linux desteği yeni; çalışmayan bir şey görürsen [bize bildir](../../issues/new/choose).

## Özellikler

### Her kurulum ayrı durur

Her kurulumun kendi sürümü, modları ve dünyaları vardır; birini bozarsan diğerleri etkilenmez. Vanilla, Fabric, Quilt, Forge ve NeoForge desteklenir. Prism Launcher, PolyMC, CurseForge ve resmi launcher'daki kurulumlarını içe aktarabilir ya da bir `.mrpack` dosyası açabilirsin.

![Beş örnek kurulumun olduğu Kurulumlar sayfası](img/tr/kurulumlar.webp)

### Modrinth ve CurseForge'dan modlar ve mod paketleri

İki katalogda da launcher'ın içinden arama yaparsın. Zen kurulumuna uyan dosyayı seçer; modları, mod paketlerini, kaynak paketlerini, shader'ları ve veri paketlerini kurar.

![Mod paketi arama sonuçları](img/tr/mod-paketleri.webp)

### Çökmeler sade dille açıklanır

Zen az bellek, yanlış Java sürümü, eksik ya da uyumsuz mod ve ekran kartı sürücüsü hatası gibi bilinen nedenleri tanır ve ne deneyeceğini söyler.

![Üstünde çökme açıklaması olan oyun kaydı](img/tr/cokme.webp)

### Sunucular ve skinler

Oyuncu sayısını ve gecikmeyi girmeden görür, launcher'dan doğrudan bağlanırsın. Skinlerini kitaplıkta saklar, giymeden önce üç boyutlu önizlersin.

| Sunucular | Skinler |
| --- | --- |
| ![Sunucular sayfası](img/tr/sunucular.webp) | ![Üç boyutlu önizlemeli skin kitaplığı](img/tr/skinler.webp) |

### Ayrıca

- Dünya yedekleme ve geri yükleme, ekran görüntüsü galerisi
- Bilgisayarına göre seçilen, istersen değiştirebileceğin bellek ve Java ayarları
- 16 dilde arayüz

## Güvenlik ve gizlilik

- **Giriş:** Microsoft'un kendi sayfasında yapılır. Zen şifreni görmez.
- **Oturum:** Oturum anahtarın yalnızca bilgisayarında durur: Windows'ta Kimlik Bilgisi Yöneticisi'nde, Linux'ta GNOME Keyring ya da KWallet'ta.
- **İndirmeler:** Oyun dosyaları ile Modrinth ve CurseForge'dan inen modlar, yayınlanan özetleriyle karşılaştırılır.
- **İzleme:** Reklam ve kimliğini gösteren bir izleme yoktur. Zen günde bir kez açıldığını yalnızca sürümü ve işletim sisteminle bildirir; ülkelere göre günlük toplamlar tutulur, IP adresi saklanmaz. Microsoft Store sürümü bunu göndermez. Sorun raporu yalnızca sen Gönder'e basınca iletilir.

[Gizlilik metninin](https://zenlauncher.net/gizlilik) tamamını okuyabilirsin.

## Gerekenler

- 64 bit Windows 10 ya da 11, ya da 64 bit Linux (Ubuntu 22.04 ve sonrası ya da benzeri)
- Linux'ta oturumun açık kalması için GNOME Keyring ya da KWallet
- Minecraft: Java Edition'a sahip bir Microsoft hesabı

macOS sürümü planlanıyor.

## Geri bildirim

Hataları ve önerilerini [Issues](../../issues) bölümüne yaz. Güvenlik açıkları ve özel konular için: [glassbitgamesstudio@gmail.com](mailto:glassbitgamesstudio@gmail.com).

Bu depo sürümler ve geri bildirim içindir, kaynak kodu içermez.

---

Zen Launcher resmi bir Minecraft ürünü değildir. Mojang veya Microsoft tarafından onaylanmamıştır ve onlarla bağlantılı değildir. Ekran görüntülerindeki kurulumlar ve sunucular örnektir. Mod paketleri yapımcılarına aittir.
