# AGENTS.md — napsam Kod Ajanı Kuralları

## 1. Ürün Kuralları
- **Web Paritesi:** Web'de olmayan özellik eklenmez (iş mantığı, motor, ayrıştırıcı birebir eşlenir).
- **Sadelik:** Onboarding, üyelik, izin, reklam, analitik yok. Toplam ekran sayısı en fazla 3 (Home, Saved, Privacy).
- **Konum Bağımsız:** Şehir/ilçe/koordinat alanı ve sorgusu yoktur, eklenemez.
- **Offline-First:** 500 gömülü öneriyle internetsiz tam çalışır. Ağ hataları kullanıcıya yansıtılmaz.

## 2. Modül & Mimari Kuralları
- **Bağımlılık Yönü:** `:app` -> `:feature:*`, `:core:*` | `:feature:*` -> `:core:model`, `:core:designsystem`, `:core:domain`.
- **İzolasyon:** Feature modülleri birbirini ve `:core:data`'yı göremez.
- **Saf Modüller:** `:core:model` ve `:core:domain` saf Kotlin'dir; Android bağımlılığı içeremez.
- **UDF & State:** ViewModel tek bir `StateFlow<UiState>` açar. `UiState` immutable'dır. `LiveData` ve `GlobalScope` yasaktır.
- **Navigation:** Navigation 3 kullanılır; feature'lar kendi rotalarını tanımlamaz, `:app` bağlar.

## 3. Yasaklar
- **Commit atma.**
- Fragment ve XML layout kullanma; Compose şarttır.
- Çıplak renk/ölçü (`Color(0xFF...)`, `16.dp`) yazma; `:core:designsystem` token'larını kullan.
- Modül derleme dosyalarında çıplak kütüphane sürümü tanımlama (`libs.versions.toml` şart).
- `runBlocking` (ana thread'de), `GlobalScope`, düz `collectAsState()` kullanma (`collectAsStateWithLifecycle()` şart).
- İstemciye API/Supabase anahtarı veya doğrudan veritabanı erişimi ekleme.

## 4. Kullanılacak Komutlar
- Biçim, Lint ve Test: `./gradlew check verifyRoborazziDebug`
- Hata ayıklama derleme/yükleme: `./gradlew :app:installDebug`
- Sürüm derlemesi: `./gradlew :app:assembleRelease`
- Ekran görüntüsü güncelleme (bilerek değiştiyse): `./gradlew recordRoborazziDebug`

## 5. "Bitti" Tanımı (Definition of Done)
- Kod `./gradlew check verifyRoborazziDebug` test ve kontrollerinden hatasız geçmelidir.
- Mevcut hiçbir test kırılmamış ve web parite sözleşmesi bozulmamış olmalıdır.
