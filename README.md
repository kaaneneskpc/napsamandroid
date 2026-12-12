<div align="center">

# napsam.

### “Ne yapsam ya?” diyene tek dokunuşla tek bir somut fikir — Android

Bütçene uyan, **şu an ve bulunduğun yerde** yapabileceğin tek bir eylem.<br>
Sonsuz liste yok, kaydırma yok, kararsızlık yok. İnternet olmadan da çalışır.

[![Web](https://img.shields.io/badge/web-napsam.vercel.app-e8744f?style=for-the-badge)](https://napsam.vercel.app)
[![Web reposu](https://img.shields.io/badge/web%20reposu-kaaneneskpc%2Fnapsam-24292f?style=for-the-badge&logo=github)](https://github.com/kaaneneskpc/napsam)

![Kotlin](https://img.shields.io/badge/Kotlin-2.4.20-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-BOM%202026.09-4285F4?logo=jetpackcompose&logoColor=white)
![Android](https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3DDC84?logo=android&logoColor=white)
![Tests](https://img.shields.io/badge/test-117-4c1)
![Parite](https://img.shields.io/badge/web%20paritesi-888%20vaka-e8744f)

</div>

<p align="center">
  <img src="docs/play/assets/ekran-01-ana-ekran.png" alt="Ana ekran, açık tema" width="23%">
  &nbsp;
  <img src="docs/play/assets/ekran-02-oneri-karti.png" alt="Öneri kartı, açık tema" width="23%">
  &nbsp;
  <img src="docs/play/assets/ekran-07-oneri-karti-koyu.png" alt="Öneri kartı, koyu tema" width="23%">
  &nbsp;
  <img src="docs/play/assets/ekran-08-kaydedilenler-koyu.png" alt="Kaydedilenler, koyu tema" width="23%">
</p>
<p align="center"><sub>Ana ekran · öneri kartı · koyu tema · Kaydedilenler — R8'li sürüm derlemesinden</sub></p>

---

## Fikir

Çoğu uygulama seni ekranda tutmak için tasarlanır. NAPSAM tam tersini hedefler:

> Uygulamayı açarsın, **10 saniyede** fikri alırsın, **uygulamayı kapatırsın** ve o şeyi yaparsın.

Bu repo, [web sürümünün](https://github.com/kaaneneskpc/napsam) Android karşılığıdır. İçerik ve akış web'in
**birebir aynısıdır**; görünüm Stitch'teki son mobil tasarımdan gelir. Web'de olmayan bir özellik Android'e
eklenmez.

## Nasıl çalışır?

1. **Bütçeni seç:** Bedava · Az · Orta · İyi · Bol
2. İstersen **bir kelime seç ya da yaz** (kahve, dışarı, arkadaşımla…). Bu adım tamamen isteğe bağlı.
3. **NAPSAM?** butonuna bas. Karşına tek bir kart çıkar: ne yapacağın, 2-3 adımda nasıl yapacağın ve plan tutmazsa alternatifi.

Beğenmezsen **Başka fikir**, beğenirsen **Kaydet** ya da **Tamam, yapıyorum**. Uygulama açılır açılmaz bir
öneri hazırdır; hiçbir şeye dokunmadan da fikir alırsın.

| Daraltma paneli | Kaydedilenler | Gizlilik |
|---|---|---|
| <img src="docs/play/assets/ekran-03-daraltma-paneli.png" alt="Kelime seçimi" width="260"> | <img src="docs/play/assets/ekran-04-kaydedilenler.png" alt="Kaydedilenler" width="260"> | <img src="docs/play/assets/ekran-05-gizlilik.png" alt="Gizlilik ve KVKK aydınlatma metni" width="260"> |

## Öne çıkanlar

| | |
|---|---|
| 📴 **İnternetsiz tam çalışır** | 500 öneri uygulamaya gömülü, öneri motoru cihazda çalışır. İnternet yalnızca güncel bütçe tablosunu ve değişen içeriği indirmek için kullanılır. |
| 🪞 **Web ile birebir** | Motor, metin ayrıştırıcı, rozetler ve haftalık tema web'in Python kodundan Kotlin'e taşındı; web'den dışa aktarılan 888 vaka ile test edilir. |
| 🔄 **Güvenli içerik güncellemesi** | Sunucudaki içerik değişince yenisi indirilir. Şema, sayı, tekrar ve bilinmeyen alan denetiminden geçmeyen içerik yazılmaz; geçen içerik tek transaction'da değişir, kayıtların korunur. |
| 🔒 **Gizlilik önce** | Üyelik, kimlik, reklam, analiz ve konum yok. Kayıtlar yalnızca telefonda durur, buluta yedeklenmez. Yazdığın metin cihazdan çıkmaz. |
| ♿ **Erişilebilir** | %200 yazı boyutunda taşmayan düzen, TalkBack etiketleri, 48 dp dokunma alanları. |
| 🌗 **Açık / koyu tema** | Seçim cihazda saklanır; geniş ekranda içerik web'deki gibi 760 dp genişlikte ortalanır. |

## Web ile birebirlik

Android'deki mantık web'den tahminle değil, **sözleşmeyle** taşındı. Web reposundaki `export_mobile` komutu
içeriği ve parite vakalarını [`contract/`](contract/) klasörüne dışa aktarır; testler bu dosyaları okur.

| Dosya | Ne doğrular | Vaka |
|---|---|---|
| `parity/engine.json`, `sample.json`, `candidates.json`, `relax.json` | Öneri motoru: sert filtreler, puanlama, örnekleme, filtre gevşetme | 23 + 13 + 73 + 6 |
| `parity/textmode.json` | "Yaz" modu metin ayrıştırıcısı | 164 cümle |
| `parity/badges.json` | Kart rozetleri (maliyet, süre, mekân, kiminle) | 500 öneri |
| `parity/theme.json` | Haftalık tema rotasyonu | 80 hafta |
| `parity/budget.json`, `chips.json` | Asgari ücrete bağlı bütçe tutarları, saate göre kelime seti | 5 ücret, 24 saat |

"Yaz" ayrıştırıcısı ayrıca **cihazda** da test edilir: Android'in regex motoru (ICU) JVM'den farklıdır ve bu
fark bir kez uygulamayı çökertmişti (`(?U)` bayrağı). JVM testleri bunu göremez.

## Mimari

```mermaid
flowchart TD
    app[":app<br/>kabuk · Navigation 3 · tema · splash"]
    home[":feature:home"]
    saved[":feature:saved"]
    privacy[":feature:privacy"]
    ui[":core:ui<br/>öneri kartı · rozet metinleri"]
    ds[":core:designsystem<br/>tema · bileşenler"]
    data[":core:data<br/>Room · DataStore · Ktor"]
    domain[":core:domain<br/>motor · ayrıştırıcı · repository arayüzleri"]
    model[":core:model"]
    bench[":benchmark<br/>Baseline Profile · Macrobenchmark"]

    app --> home & saved & privacy & data
    home --> ui
    saved --> ui
    home & saved & privacy --> ds & domain
    ui --> ds & model
    data --> domain
    domain --> model
    bench -.->|ölçer| app
```

- **Tek yönlü bağımlılık:** feature modülleri birbirini ve `:core:data`'yı görmez; yalnızca `:core:domain`'deki
  arayüzleri kullanır. Uygulamaları Hilt ile `:app` bağlar.
- **`:core:model` ve `:core:domain` saf Kotlin** (Android bağımlılığı yok, explicit API); motor JVM'de hızlıca
  test edilir.
- **Offline-first:** ilk açılışta gömülü içerik Room'a aktarılır; config 12 saatte bir, içerik yalnızca sürümü
  değiştiğinde indirilir. Ağ hatası hiçbir zaman kullanıcıya yansımaz, her çağrı bir `Outcome` döner.
- **UI:** Jetpack Compose, `StateFlow` + tek `UiState`, Navigation 3 ile üç ekran (Ana ekran, Kaydedilenler,
  Gizlilik); süreç ölümünden sonra ekran ve geri yığını korunur.
- **Derleme mantığı `build-logic/` convention plugin'lerinde:** modül build dosyaları yalnızca eklenti ve
  bağımlılık listeler; sürümler tek bir kataloğda (`gradle/libs.versions.toml`).

## Teknolojiler

| Katman | Seçim |
|---|---|
| Dil ve derleme | Kotlin 2.4.20 (built-in), AGP 9.4.0, Gradle 9.7.1, KSP, JDK 21 |
| Arayüz | Jetpack Compose (BOM 2026.09.00), Navigation 3, Core SplashScreen |
| Veri | Room 2.8.5, DataStore 1.2.1 (kotlinx.serialization ile tipli), Ktor 3.5.2 |
| DI | Hilt 2.60.1 |
| Test | JUnit 4, Robolectric 4.17, Roborazzi 1.74, Turbine, Ktor MockEngine |
| Performans | Baseline + Startup Profile, Macrobenchmark 1.5.0, R8 |
| Kod kalitesi | Spotless + ktlint + Compose kuralları, Android Lint (hata = derleme durur) |
| Hedef | minSdk 26 · targetSdk 37 · yalnızca Türkçe |

## Proje yapısı

```
app/                    uygulama kabuğu: MainActivity, NapsamApp (Navigation 3), tema tercihi, ikon
feature/
  home/                 ana ekran: bütçe, NAPSAM?, daraltma paneli, öneri kartı
  saved/                Kaydedilenler
  privacy/              Gizlilik (KVKK aydınlatma metni)
core/
  model/                veri modelleri (saf Kotlin)
  domain/               öneri motoru, metin ayrıştırıcı, bütçe, haftalık tema, repository arayüzleri
  data/                 Room, DataStore, Ktor istemcisi, içerik içe aktarma ve güncelleme
  designsystem/         renkler, tipografi, bileşenler (Stitch tasarımı)
  ui/                   öneri kartı ve rozet metinleri
benchmark/              Baseline Profile üretimi, açılış ve kaydırma ölçümü
build-logic/            convention plugin'ler
contract/               web'den dışa aktarılan içerik ve parite vakaları
docs/                   plan, CI, sürüm, workshop, Play belgeleri, tasarım, workshop
napsam-ajan-skill-paketi.zip   kod ajanları (.agents/agents/) ve skill'ler (.agents/skills/)
```

## Derleme ve çalıştırma

Gereken: JDK 21 ve Android SDK (API 37). Gradle JDK'yı `gradle/gradle-daemon-jvm.properties`'ten seçer.

```bash
git clone https://github.com/kaaneneskpc/napsamandroid.git
```

```bash
./gradlew :app:installDebug
```

Sürüm derlemesi (R8, Baseline Profile dahil). İmza bilgisi yoksa hata ayıklama anahtarıyla imzalanır; gerçek
imzalama için [`docs/RELEASE.md`](docs/RELEASE.md):

```bash
./gradlew :app:assembleRelease
```

Uygulama ek bir yapılandırma ya da gizli anahtar istemez. İstemcide API anahtarı yoktur ve gerekmez.

## Test

Biçim, lint, birim + parite + ekran görüntüsü testleri — CI'daki PR denetimiyle aynı komut:

```bash
./gradlew check verifyRoborazziDebug
```

| Tür | Nerede | Ne yapar |
|---|---|---|
| Birim ve parite (117) | `*/src/test` | Motor, ayrıştırıcı, bütçe, repository'ler ve ViewModel'ler; web vakalarıyla karşılaştırma |
| Ekran görüntüsü (16 golden) | Roborazzi | Açık/koyu tema, %200 yazı, en uzun Türkçe metin; tasarımdan sapma farkı yakalanır |
| Cihaz paritesi | `core/data/src/androidTest` | 164 "Yaz" cümlesi ART + ICU üzerinde |
| Ölçüm | `benchmark/` | Soğuk açılış (profilli / profilsiz), kaydırma kare süreleri |

Cihaz testleri için emülatör ya da telefon bağlıyken:

```bash
./gradlew :core:data:connectedDebugAndroidTest
```

Ekran görüntülerini güncellemek (tasarım bilerek değiştiyse):

```bash
./gradlew recordRoborazziDebug
```

## Performans

Emülatörde (Pixel 9 Pro, API 37), R8'li sürüm, 10 tur medyanı. Ayrıntı ve yöntem: [`benchmark/README.md`](benchmark/README.md).

| Ölçüm | Profilsiz | Baseline Profile ile | Hedef |
|---|---|---|---|
| Soğuk açılış, ilk kare | 209 ms | **158 ms** | < 800 ms |
| Açılış → ilk öneri | 293 ms | **209 ms** | < 1 sn |

Profil yeniden üretmek için (bağlı cihaz gerekir):

```bash
./gradlew :app:generateReleaseBaselineProfile
```

APK boyutu R8 sonrası ~1,9 MB.

## CI

| İş akışı | Ne zaman | Ne yapar |
|---|---|---|
| [`pr.yml`](.github/workflows/pr.yml) | her PR, `main`'e push | biçim, lint, birim + parite + ekran görüntüsü testleri, R8'li sürüm derlemesi |
| [`release.yml`](.github/workflows/release.yml) | `v*` etiketi | yönetilen emülatörde Baseline Profile, imzalı AAB |
| [`screenshots.yml`](.github/workflows/screenshots.yml) | elle | golden ekran görüntülerini Linux'ta yeniden kaydeder |

Action'lar commit SHA'sıyla sabit, izinler salt okunur, PR denetimi hiçbir sır kullanmaz. Ayrıntı:
[`docs/CI.md`](docs/CI.md).

**Branch koruması:** `main` (varsayılan branch) bir GitHub ruleset'iyle korunur: branch silinemez
(*Restrict deletions*) ve force push yapılamaz (*Block force pushes*). Normal push ve PR akışı aynen çalışır.
Ayar: repo → *Settings → Rules → Rulesets*.

## Yapay zekâ ajanları ve skill'ler

Repo, kod ajanları için hazır bir ekip paketiyle gelir:
[`napsam-ajan-skill-paketi.zip`](napsam-ajan-skill-paketi.zip). İçinde **14 ajan** ve **7 skill** var. Paket,
[workshop'ta](docs/ROADMAP.md) elle kurulan iki ajanın (`android-dev`, `ui-reviewer`) tam ekibe
genişletilmiş hâlidir. Antigravity (`agy`) biçiminde yazıldı: her ajan kendi klasöründe bir `agent.md`.

```bash
unzip napsam-ajan-skill-paketi.zip   # proje kökünde: .agents/agents/ ve .agents/skills/ oluşur
```

Bütün ajanlar işe proje kökündeki `AGENTS.md`'yi okuyarak başlar. Bu dosya repoda yok; workshop'un 2. adımında
spec'ten üretilir. Paketi açmadan önce onu oluştur.

**Ortak kurallar** (her ajanda aynı): kanıt varsayımdan önce gelir, spec maddesi numarasıyla alıntılanır
(ör. B12, C11-K21). Git'te sadece okuma yapılır: commit, push, `checkout`, `restore`, `reset` yok. Mevcut test
silinmez ya da gevşetilmez. Sonuç exit code'dan okunur. Yeni bağımlılık, `build-logic/`, `contract/`, `:app`
navigasyonu, manifest izinleri ve ortak tasarım token'ları için önce kullanıcıya sorulur.

### Ajanlar

| Ajan | Ne zaman | Dosya yazar mı? | Model |
|---|---|---|---|
| `issue-reader` | GitHub issue/PR'ını `gh` ile okuyup spec maddesine bağlamak | Hayır | flash |
| `spec-reader` | Spec, PLAN, DESIGN, RELEASE'ten bir işin kurallarını çıkarmak | Hayır | flash |
| `analyzer` | Değişiklikten önce etki analizi: çağrı yerleri, golden'lar, testler, riskler | Hayır | inherit |
| `android-dev` | Kotlin ve Compose kodu yazmak | Evet | flash |
| `navigation-engineer` | Navigation 3 rotaları, geri yığını, kısayollar | Evet | flash |
| `stitch-designer` | Stitch tasarımını `:core:designsystem` token'larına taşımak | Evet | flash |
| `test-writer` | ViewModel, repository, Compose ve ekran görüntüsü testi (sadece `src/test`, `src/androidTest`) | Evet | flash |
| `error-fixer` | Çökme ya da derleme hatasının kök nedenini bulup en küçük düzeltmeyi yapmak | Evet | inherit |
| `code-reviewer` | Diff'i doğruluk ve B19 yasakları açısından incelemek | Hayır | inherit |
| `ui-reviewer` | Golden, %200 yazı, kontrast, TalkBack kontrolü (B12) | Hayır | flash |
| `parity-guard` | Motor, ayrıştırıcı, rozet ve temayı web sözleşmesiyle karşılaştırmak (888 vaka) | Hayır | flash |
| `security-reviewer` | Ağ, izin, log, depolama ve bağımlılık değişikliklerinde gizlilik kapısı | Hayır | inherit |
| `release-guard` | Sürümden önce R8'li derleme ve cihaz denemesi | Hayır | inherit |
| `doc-updater` | Koddan sonra README ve `docs/*.md`'yi güncellemek | Sadece belge | flash |

Yazma izni olan 6 ajan var; kalan 8'i salt okunur, yani kontrol ettiği kodu değiştiremez.

### Tipik akış

```mermaid
flowchart LR
    issue[issue-reader] --> spec[spec-reader] --> analyzer
    analyzer --> dev[android-dev<br/>navigation-engineer<br/>stitch-designer]
    dev --> test[test-writer]
    test --> review[code-reviewer]
    review --> gates{{ui-reviewer · parity-guard<br/>security-reviewer · release-guard}}
    gates --> doc[doc-updater]
    gates -. kırmızı .-> fix[error-fixer] --> test
```

`code-reviewer` hangi kapının çalışması gerektiğini raporunda söyler: UI → `ui-reviewer`, motor →
`parity-guard`, ağ/izin → `security-reviewer`, kütüphane → `release-guard`. Commit'i her zaman insan atar.

### Skill'ler

| Skill | Ne zaman |
|---|---|
| `napsam-build-verify` | "Derleniyor mu, testler geçiyor mu?" ve bir işi bitirmeden önce: değişen modüller, CI ile aynı komut |
| `napsam-compose-screen` | Yeni ekran, bileşen ya da `UiState` eklerken (`feature/home` referans) |
| `napsam-design-sync` | Tasarımdan token ya da bileşen taşırken; `stitch-designer`'ın tarif kitabı |
| `napsam-ui-defect-map` | Görsel hatayı (taşma, kontrast, kayma) mekanizmasına bağlamak |
| `napsam-local-repro` | Hatayı cihazda üretmek: süreç ölümü, %200 yazı, koyu tema, uçak modu, R8'li sürüm |
| `napsam-content-update` | Öneri içeriği ve `contract/` güncelleme akışı |
| `napsam-commit-message` | Commit mesajı önerirken (sadece metin üretir) ve commit öncesi engeller |

## Gizlilik

- Üyelik, e-posta, telefon, konum, reklam kimliği, cihaz kimliği yok; reklam ve analiz aracı yok.
- Kaydettiğin, geçtiğin ve "yapıyorum" dediğin öneriler ile tema tercihin **yalnızca telefonda** durur; buluta
  yedeklenmez. Silmek için uygulamanın verilerini temizlemek ya da uygulamayı kaldırmak yeter.
- İnternet yalnızca bütçe tablosu ve içerik indirmek içindir; isteklerde senden hiçbir bilgi gitmez.
- Şifresiz trafik kapalı (Network Security Config), sürüm derlemesinde log yok.

KVKK aydınlatma metni uygulamada **Gizlilik** ekranında ve [web'de](https://napsam.vercel.app/gizlilik/)
bulunur. Play Data Safety taslağı: [`docs/play/data-safety.md`](docs/play/data-safety.md).

## Workshop: ajan disiplini

Bu uygulama baştan sona bir kod ajanıyla, tek bir spesifikasyonla yazıldı. **DevFest 2026** konuşmam
“AI Kod Yazıyor, Peki Kuralları Kim Koyuyor?” bu repoyu anlatır; workshop bölümünde aynı disiplin adım adım kurulur.

| Adım | Ne kurulur |
|---|---|
| 01 | `AGENTS.md`: spec'ten en fazla 40 satırlık kural dosyası |
| 02 | İki ajan: `android-dev` yazar, `ui-reviewer` yalnızca kontrol eder |
| 03 | İzinler (commit ve push yasak) ve biçim hook'u (`spotlessApply`) |
| 04 | Özellik: kartı paylaş. Prompt → plan → onay → yazan ajan → kontrol eden ajan → fark |
| 05 | Kaydedilenler'de geri al ve kısayol: iki alt ajan paralel |

- **Ekran kayıtları ve notlar:** [`docs/workshop/`](docs/workshop/README.md) (17 kayıt)
- **Prompt'ların tam metni:** [`docs/ROADMAP.md`](docs/ROADMAP.md)

<p align="center">
  <img src="docs/workshop/screenshots/16-share-diff-once.png" alt="Öneri kartı, değişiklikten önce" width="30%">
  &nbsp;&nbsp;
  <img src="docs/workshop/screenshots/16-share-diff-sonra.png" alt="Öneri kartı, paylaş düğmesi eklendikten sonra" width="30%">
</p>
<p align="center"><sub>Workshop'ta eklenen paylaş düğmesi: önce · sonra</sub></p>

## Belgeler

| Belge | İçerik |
|---|---|
| [`docs/PLAN.md`](docs/PLAN.md) | Faz faz ne yapıldı, alınan kararlar |
| [`docs/napsam-android-prompt.md`](docs/napsam-android-prompt.md) | Spesifikasyon |
| [`docs/ROADMAP.md`](docs/ROADMAP.md) | Workshop kurulumu ve prompt'ların tam metni |
| [`docs/workshop/`](docs/workshop/README.md) | Workshop ekran kayıtları ve adım adım notlar |
| [`docs/RELEASE.md`](docs/RELEASE.md) | Upload anahtarı, Play App Signing, sürüm kontrol listesi, R8 notları |
| [`docs/CI.md`](docs/CI.md) | İş akışları, sırlar, ilk çalıştırmada bakılacaklar |
| [`docs/ROADMAP.md`](docs/ROADMAP.md) | Workshop: ajanları kurmak ve üç özelliği ajanlarla geliştirmek |
| [`docs/play/`](docs/play/) | Mağaza metinleri, içerik formları, Data Safety, görseller |
| [`docs/design/`](docs/design/) | Stitch tasarımı (açık / koyu) |
