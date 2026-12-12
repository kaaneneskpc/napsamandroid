# Workshop: Ajan disiplinini bir projeye kurmak

**DevFest Çanakkale 2026 · “AI Kod Yazıyor, Peki Kuralları Kim Koyuyor?”** konuşmasının workshop bölümü. Sahnede altı kritik anı gösterdim; burada on yedi kaydın tamamı ve her adımın notu var.

Proje bu repo: **napsam** Android. Araç: **Antigravity CLI (`agy`)**.

> Kullandığım prompt'ların tam metni ve kurulum adımları: [`docs/ROADMAP.md`](../ROADMAP.md). Bu sayfa aynı adımların ekran kayıtlarını ve her kayıtta ne olduğunu anlatır.

## Gerekenler

- Android Studio
- JDK 21
- Emülatör ya da cihaz
- Antigravity CLI (`agy`)

## Başlamadan

```bash
cd napsam
agy --mode=accept-edits --effort low
```

`accept-edits` dosya düzenlemelerini onay beklemeden yapar; komut izinleri 03. adımda açılır.

## Akış

| Adım | Ne kuruyoruz | Kayıtlar |
|---|---|---|
| 01 | `AGENTS.md`: spec'ten kısa, net kurallar | 01–03 |
| 02 | İki ajan: biri yazar, biri kontrol eder | 04–05 |
| 03 | İzinler ve biçim hook'u | 06–07 |
| 04 | Özellik: kartı paylaş (prompt → plan → alt ajan → kontrol → fark) | 08–17 |
| 05 | Kaydedilenler'de geri al + kısayol: iki alt ajan paralel | kayıt yok, prompt [`ROADMAP.md`](../ROADMAP.md) 7. adımda |

Aynı döngü her özellikte tekrar eder: **prompt → plan → onay → yazan ajan → kontrol eden ajan → farkı insan inceler → commit'i insan atar.**

---

## Adım 01 · AGENTS.md

### 01 · Kuralları ajana ver

`PROMPT` — Spec ve README'den en fazla 40 satırlık bir AGENTS.md istiyoruz. Önce metni görmek şartıyla.

![agy açılış ekranı ve AGENTS.md yazdıran ilk prompt](screenshots/01-agents-prompt.png)

agy'yi proje kökünde açtık. İlk prompt: spec ve README'yi okuyup en fazla 40 satırlık bir AGENTS.md yazması. Dosyayı yazmadan önce metni bize göstermesini özellikle istiyoruz.

### 02 · Önce taslak, sonra dosya

`CEVAP` — agy beş başlıklı taslağı gösterdi ve kaydetmeden önce onay istedi.

![agy'nin gösterdiği AGENTS.md taslağı: ürün kuralları, modül kuralları, yasaklar, komutlar, bitti tanımı](screenshots/02-agents-draft.png)

agy dosyayı hemen yazmadı, önce taslağı gösterdi: ürün kuralları, modül kuralları, yasaklar, komutlar ve bitti tanımı. Yasakların ilk satırı “Commit atma”. Burada metni okuyup gereksizi siliyoruz.

### 03 · Onaydan sonra yazıldı

`CEVAP` — “Onaylıyorum” deyince AGENTS.md kaydedildi: 32 satır, “Commit atma” satırı içinde.

![Onaylıyorum yazıldıktan sonra AGENTS.md'nin 32 satır olarak kaydedildiğini gösteren çıktı](screenshots/03-agents-saved.png)

Onay verince dosyayı yazdı ve satır sayısını kendisi kontrol etti: 32 satır, sınırın altında. Kontrolümüz basit: “Commit atma” satırı orada mı? Orada.

## Adım 02 · İKİ AJAN

### 04 · Biri yazar, biri kontrol eder

`PROMPT` — android-dev dosya yazabilir. ui-reviewer sadece okur ve test çalıştırır.

![İki ajanı tanımlayan prompt ve agy'nin find komutu için izin sorusu](screenshots/04-agents-two.png)

İkinci prompt iki ajan tanımlıyor. android-dev kodu yazıyor; ui-reviewer'ın araçlarında dosya yazma yok. Altta agy'nin bir komut için izin istediğini görüyorsunuz. 2'yi ya da 3'ü seçince aynı komutu bir daha sormuyor.

### 05 · İki ajan hazır

`CEVAP` — Dosyalar .agents/agents/ altında. ui-reviewer kod değiştiremez, çünkü yazma aracı yok.

![İki ajanın .agents/agents altına kaydedildiğini ve yetki ayrımını özetleyen agy cevabı](screenshots/05-agents-ready.png)

İki ajan kaydedildi. agy yetki ayrımını kendisi özetledi: yazan ajanın yazma araçları var, kontrol edenin yok. Konuşmadaki yetki tablosunun canlı hali bu.

## Adım 03 · İZİNLER VE HOOK

### 06 · İzinler ve biçim hook'u

`PROMPT` — Commit ve push yasak. gradlew, git status ve git diff serbest. Her turun sonunda spotlessApply.

![İzin kurallarını ve Stop hook'unu isteyen prompt](screenshots/06-hook-prompt.png)

Alt ajanların onay beklemeden çalışması bu adıma bağlı. Commit ve push yasak, build ve git okuma komutları serbest. Bir de her turun sonunda biçimlendirme çalışsın diye hook istiyoruz.

### 07 · hooks.json yazıldı

`CEVAP` — Stop olayına ./gradlew spotlessApply bağlandı. İzin kurallarını /permissions ekranından ekliyoruz.

![Oluşturulan hooks.json içeriği ve izin kurallarının hatırlatması](screenshots/07-hook-result.png)

Hook dosyası hazır: ajan her durduğunda biçimlendirme kendiliğinden çalışıyor. İzinleri ise agy dosyaya yazmıyor, /permissions ekranından bizim eklememizi istiyor. Deny her zaman allow'dan önce gelir.

## Adım 04 · ÖZELLİK 1: KARTI PAYLAŞ

### 08 · Dosyaları prompt'ta veriyoruz

`PROMPT` — CONTEXT, GOAL, CONSTRAINT, VERIFY, OUTPUT. Ajan aramakla vakit kaybetmiyor.

![Kartı paylaş özelliği için yapılandırılmış prompt](screenshots/08-share-prompt.png)

İlk özellik: öneri kartına paylaş düğmesi. Prompt'un iskeleti konuşmadaki şablonla aynı. Dokunulacak beş dosyayı kendimiz yazdık; ajan kod aramakla vakit kaybetmiyor. Önce plan istiyoruz.

### 09 · Önce testler, sonra plan

`CEVAP` — agy mevcut testleri çalıştırdı, yeşil olduğunu gördü ve plan dosyasını yazdı.

![Testlerin geçtiğini ve karti_paylas_plan.md dosyasının yazıldığını gösteren agy çıktısı](screenshots/09-share-plan.png)

Koda dokunmadan önce mevcut testleri koşturdu: BUILD SUCCESSFUL. Sonra planı ayrı bir dosyaya yazdı ve onay bekledi. Plan onayı sadece bu özellikte var; “önce plan” alışkanlığını göstermek için.

### 10 · Planın içi

`CEVAP` — Hedef, kısıtlar ve modül modül değişiklikler. Onay gelmeden tek satır kod yazılmıyor.

![karti_paylas_plan.md: hedef, kapsam, kısıtlar ve core:designsystem değişiklikleri](screenshots/10-share-plandoc.png)

Planı agy'nin içinde açtık. Hedef, paylaşılacak metnin biçimi, kısıtlar ve modül modül değişiklikler. Kısıtlar bizim prompt'tan geliyor: tek ana düğme, yeni kütüphane yok, commit yok.

### 11 · Plan onaylandı, iş alt ajana geçti

`AJAN` — Onayı /artifact ekranından verdik. Ana ajan beş dosyalık işi android-dev'e devretti.

![Planın onaylandığını ve android-dev alt ajanının başlatıldığını gösteren agy çıktısı](screenshots/11-share-approve.png)

Planı /artifact ekranından onayladık. Ana ajan işi kendisi yapmıyor, android-dev'i başlatıyor ve ona beş maddelik bir iş listesi veriyor. Bittiğinde sırada ui-reviewer var.

### 12 · android-dev işin başında

`AJAN` — Ana ajan işi android-dev'e verdi. İlk adım: AGENTS.md'yi okumak.

![android-dev alt ajanının aldığı prompt, araçları ve ilk adımları](screenshots/12-share-agent.png)

Plan onaylanınca ana ajan işi android-dev'e devretti. Alt ajanın içine girip bakabiliyoruz: aldığı prompt, araçları ve adımları. İlk iş AGENTS.md'yi okumak, sonra spec maddelerini arıyor.

### 13 · Alt ajan onay bekliyor

`ONAY` — Oturum varsayılan modda açılınca her dosya düzenlemesi soruluyor. Ctrl+K onaylar.

![android-dev alt ajanının NapsamIcons.kt düzenlemesi için onay beklediğini gösteren agy ekranı](screenshots/13-share-blocked.png)

Alt ajan ana oturumun izinlerini devralıyor. Oturumu varsayılan modda açtığımız için her düzenlemede durdu. Çözüm: agy'yi --mode=accept-edits ile açmak ya da çalışırken Shift+Tab ile o moda geçmek. Ctrl+K bekleyen işlemi onaylar.

### 14 · Test kırıldı, düzeltti, yeniden koştu

`CEVAP` — İlk test turu kırmızı. agy SuggestionCard.kt'yi düzeltti, testleri tekrar çalıştırdı ve ui-reviewer'ı çağırdı.

![Testin önce başarısız olduğunu, düzeltmeden sonra yeniden çalıştığını ve ui-reviewer'ın başlatıldığını gösteren agy çıktısı](screenshots/14-share-test.png)

İlk test turu kırıldı. agy hatayı okudu, SuggestionCard.kt'yi düzeltti ve testi yeniden koşturdu. Sonra kontrol için ui-reviewer'ı başlattı. Yazan ve kontrol eden ayrı.

### 15 · ui-reviewer: KIRMIZI, beklendiği gibi

`CEVAP` — designsystem ve ui yeşil. home kırmızı: kart değişti, 6 golden farklı. Kaydetme ve commit bizde.

![ui-reviewer'ın Roborazzi doğrulama özeti: iki modül yeşil, feature:home kırmızı](screenshots/15-share-review.png)

Kontrol ajanı kırmızı döndü ve bu doğru: kart değiştiği için ekran görüntüleri farklı. Dikkat edin, golden'ı kendisi kaydetmiyor, commit de atmıyor. İkisini de bize bırakıyor; AGENTS.md'deki kural çalışıyor.

### 16 · Farkı açıp bakıyoruz

`GÖRSEL` — Değişen tek yer düğme satırı: ana düğme kendi satırında, paylaş düğmesi kalbin yanında.

| Önce (golden) | Sonra (yeni hali) |
|---|---|
| ![Değişiklikten önceki öneri kartı: Tamam yapıyorum, Başka fikir ve kalp düğmesi aynı satırda](screenshots/16-share-diff-once.png) | ![Değişiklikten sonraki öneri kartı: Tamam yapıyorum tek başına, altında Başka fikir, paylaş ve kalp düğmeleri](screenshots/16-share-diff-sonra.png) |

Kırmızıyı körü körüne kabul etmiyoruz, farkı açıyoruz. Solda eski hal, sağda yeni hal. Ana düğme tek başına kaldı, paylaş düğmesi kalbin yanına geldi. İstediğimiz buydu, o zaman golden'ı kaydedebiliriz.

### 17 · %200 yazıda taşma yok

`GÖRSEL` — Aynı kart, sistem yazı boyutu %200. Düğmeler sığıyor, dokunma alanları korunmuş.

![Yazı boyutu yüzde iki yüzken öneri kartının alt kısmı ve düğmeleri](screenshots/17-share-font.png)

Erişilebilirlik kontrolü: aynı kart yazı boyutu yüzde iki yüzken. Yeni düğme sığıyor, hiçbir şey taşmıyor. Bu kontrol de otomatik; golden testinin bir parçası. Doğruysa kaydedip commit'i biz atıyoruz.

---

## Akılda kalsın

- Yazıda kalan kural öneridir; build'i kıran kural kanundur.
- Dar rol, dar yetki: yazan ajan ile kontrol eden ajan ayrı.
- Git'e yazan ajan yok; golden kaydı ve commit insanda.
- Kırmızıyı körü körüne kabul etme: farkı aç, bak, sonra kaydet.

Kaan Enes Kapıcı · [github.com/kaaneneskpc](https://github.com/kaaneneskpc)
