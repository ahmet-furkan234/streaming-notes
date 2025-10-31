Harika 👑 TkMatE — şimdi video streaming’in güvenlik tarafına, yani **DRM (Digital Rights Management)** konusuna geçiyoruz.  
Bu, streaming dünyasında “korsanlığı önleyen zırh” gibidir.

Hazırsan konuya hem **teorik** hem de **mantıksal** şekilde derin inelim 👇

---

## 🎯 1. DRM (Digital Rights Management) Nedir?

**Tanım:**  
👉 DRM, dijital içeriklerin (özellikle video, müzik, e-kitap gibi medya dosyalarının) **yetkisiz erişim, kopyalama, indirme veya paylaşılmasını engelleyen** bir güvenlik teknolojisidir.

Yani bir kullanıcı videoyu izleyebilir ama:

- Dosyayı kopyalayamaz,
- Ekran kaydı alması zorlaştırılır,
- Videoyu sadece belirli cihaz veya tarayıcıda izleyebilir.

---

## 🧩 2. DRM’in Streaming’deki Rolü

Streaming sisteminde DRM şu şekilde çalışır:

🎬 **Video → Şifrelenir (Encrypt)**  
🔑 **Lisans sunucusu (License Server) → Anahtar dağıtır**  
🧠 **Player → Lisans doğrulaması yapar, çözümleme (decrypt) işlemini yapar**

Yani kullanıcı sadece lisansı onaylanmışsa videoyu çözebilir.

---

## 🔐 3. DRM’in Temel Mimarisi

Bir DRM sisteminde genellikle 3 ana bileşen bulunur:

|Bileşen|Açıklama|
|---|---|
|**Content Encryption**|Video dosyası belirli bir şifreleme algoritmasıyla (örneğin AES-128) şifrelenir.|
|**License Server**|Kullanıcıya video çözme (decrypt) izni veren anahtarları yönetir.|
|**Player + DRM Client**|Videoyu oynatmadan önce lisans sunucusuna kimlik doğrulama isteği gönderir, onay alırsa içeriği çözer.|

---

## ⚙️ 4. Adım Adım DRM Akışı (Mantıksal Süreç)

1. 🎞️ **Video encode edilir**
    - Video farklı bitrate’lerde hazırlanır.
    - Segmentlere ayrılır.
2. 🔐 **Şifreleme yapılır**
    - Her segment (örneğin `.ts` dosyaları) **AES-128 veya SAMPLE-AES** ile şifrelenir.
    - Şifreleme anahtarları (decryption keys) saklanır.
3. 🌐 **Video player lisans ister**
    - Kullanıcı videoyu açtığında, player lisans sunucusuna “Ben bu kullanıcıyım, izleme iznim var mı?” der.
    - Bu istek genellikle “License Request” olarak gider.
4. 🧾 **Lisans sunucusu kimlik doğrular**
    - Token, kullanıcı oturumu veya cihaz bilgisine bakar.
    - Uygun ise bir “License Response” döner → İçinde decryption key bulunur.
5. 🎥 **Player videoyu çözer (Decrypt)**
    - Player bu key ile şifreli segmentleri çözer.
    - Kullanıcı videoyu izleyebilir, ancak dosyayı dışa aktaramaz.

---

## 💡 5. Kullanılan DRM Standartları

|DRM Sistemi|Sahibi|Desteklediği Platform|
|---|---|---|
|**Widevine**|Google|Chrome, Android|
|**FairPlay**|Apple|Safari, iOS, macOS|
|**PlayReady**|Microsoft|Edge, Xbox, Windows|
|**Marlin**|Açık standart|Çeşitli TV platformları|

🎯 Yani tek bir DRM her cihazda çalışmaz.  
Gerçek dünyada genelde **çoklu DRM sistemi** kullanılır (Multi-DRM).

---

## 🧮 6. Multi-DRM (Gerçek Dünya Senaryosu)

Netflix, Amazon Prime, Disney+ gibi platformlar şunu yapar:

|Cihaz / Tarayıcı|DRM Tipi|
|---|---|
|Chrome / Android|Widevine|
|Safari / iOS|FairPlay|
|Edge / Windows|PlayReady|

Aynı video içeriği için 3 farklı DRM lisansı dağıtılır.  
Kullanıcının cihazına uygun olan otomatik seçilir.

---

## 🧱 7. DRM’de Kullanılan Protokoller

|Protokol|Açıklama|
|---|---|
|**CENC (Common Encryption)**|DASH ve HLS için ortak şifreleme standardı (AES-CTR / AES-CBC)|
|**EME (Encrypted Media Extensions)**|Tarayıcı tarafında DRM entegrasyonu (JavaScript API ile)|
|**MPEG-DASH + HLS**|DRM manifest dosyalarıyla birlikte çalışır|
|**CMAF**|DRM destekli ortak medya formatı (HLS + DASH uyumlu)|

---

## 🧩 8. Basit Akış Diyagramı

```
Kullanıcı Video Oynatır
         ↓
Player → License Server → Authentication Check
         ↓                         ↓
   Encrypted Segments        License Key
         ↓
Player Decrypts Video → İzleme başlar
```

---

## 🧠 9. Kullanılan Şifreleme Tipleri

|Tip|Açıklama|
|---|---|
|**AES-128 CBC**|En klasik HLS şifreleme türü|
|**SAMPLE-AES**|Her frame’in örnek düzeyinde şifrelenmesi (yüksek güvenlik)|
|**AES-CTR (CENC)**|DASH/CMAF ile yaygın kullanılır|

---

## 🔧 10. FFmpeg ile Basit DRM (AES-128) Şifreleme Örneği

```bash
ffmpeg -i input.mp4 \
  -hls_time 10 \
  -hls_key_info_file key_info.txt \
  -hls_playlist_type vod \
  out.m3u8
```

`key_info.txt` dosyası:

```
https://example.com/keys/key.key
key.key
0123456789abcdef0123456789abcdef
```

- 1. satır: Key URL (manifestte görünür)
- 2. satır: Lokal key dosya adı
- 3. satır: Key değeri (AES anahtarı)

Bu sistem **DRM kadar güçlü değildir**, ama **temel şifreleme mantığını** gösterir.

---

## 💪 11. DRM’in Faydaları

✅ Korsanlığı büyük ölçüde önler  
✅ Her kullanıcıya özel erişim sağlar  
✅ İçeriğin ticari değerini korur  
✅ Cihaz bazlı kontrol (ör. “sadece premium cihazlarda izlenebilir”)

---

## ⚠️ 12. DRM’in Zorlukları

❌ Karmaşık lisans altyapısı  
❌ Tarayıcı uyumluluğu sorunları  
❌ Maliyet (çoğu DRM çözümü ücretlidir)  
❌ Offline oynatma karmaşıklığı

---

## 🔒 13. Gerçek Dünya DRM Sağlayıcıları

|Sağlayıcı|Açıklama|
|---|---|
|**Google Widevine Cloud Service**|Chrome/Android uyumlu|
|**Azure Media Services (PlayReady)**|Microsoft altyapısı|
|**BuyDRM, Irdeto, CastLabs, EZDRM**|Multi-DRM çözümleri sağlar|
|**AWS MediaConvert + DRM Partnerleri**|Amazon ekosistemine entegre|
