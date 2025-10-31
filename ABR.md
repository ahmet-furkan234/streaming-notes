
## 🎬 1. ABR (Adaptive Bitrate) Nedir?

**Tanım:**  
Adaptive Bitrate Streaming (Uyarlanabilir Bit Hızı Akışı),  
izleyicinin **internet hızına, cihazına ve ağ koşullarına göre video kalitesini dinamik olarak değiştiren** bir video aktarım yöntemidir.

Yani:

> Kullanıcının bağlantısı hızlıysa 1080p,  
> yavaşlarsa 480p’ye otomatik geçer.  
> Ama video **asla durmaz.**

---

## 🧠 2. Mantığı (Nasıl Çalışır?)

1. **Video çoklu bitrate ile encode edilir.**  
    Örneğin:
    
    - 240p → 500 kbps
    - 480p → 1000 kbps
    - 720p → 2000 kbps
    - 1080p → 4000 kbps
2. **Her kalite ayrı segmentler halinde saklanır.**
    ```
    video_240p_1.m4s
    video_240p_2.m4s
    video_480p_1.m4s
    video_480p_2.m4s
    ...
    ```
3. **Manifest dosyası** (örnek: `.m3u8` veya `.mpd`) tüm bu kalite ve segmentlerin yolunu içerir.
4. **Player (istemci)** internet hızını sürekli ölçer.
    - Başlangıçta düşük kalite seçebilir.
    - Bağlantı iyileşirse kaliteyi artırır.
    - Bağlantı kötüleşirse kaliteyi düşürür.    
5. Bu geçişler **gerçek zamanlı** olur, kullanıcı fark etmez.  
    (Segment bitiminde otomatik kalite değişir.)

---

## ⚙️ 3. ABR Karar Mekanizması

Player, “hangi kaliteyi seçeyim?” sorusuna şu faktörlere göre karar verir:

|Kriter|Açıklama|
|---|---|
|**Measured Bandwidth**|Son indirilen segmentin süresi / boyutu → anlık hız ölçümü|
|**Buffer Level**|Oyuncuda ne kadar segment önceden yüklendi|
|**Latency & Stall Events**|Donma veya gecikme yaşandı mı|
|**Device Capabilities**|Ekran çözünürlüğü, CPU gücü|
|**User Preference**|Kullanıcının seçtiği maksimum kalite|

---

## 🧩 4. Örnek Manifest (HLS)

```m3u8
#EXTM3U
#EXT-X-STREAM-INF:BANDWIDTH=500000,RESOLUTION=426x240
240p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=1000000,RESOLUTION=854x480
480p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=2000000,RESOLUTION=1280x720
720p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=4000000,RESOLUTION=1920x1080
1080p.m3u8
```

Bu ana manifest (master playlist) dosyasıdır.  
Player önce bunu indirir, ardından mevcut **BANDWIDTH** değerine göre uygun kaliteyi seçer.

---

## 🚀 5. ABR'nin Faydaları

✅ **Kesintisiz oynatma:**  
Ağ hızındaki dalgalanmalar izleme deneyimini etkilemez.

✅ **Kaynak optimizasyonu:**  
Kullanıcı sadece ihtiyacı kadar bant genişliği tüketir.

✅ **Çapraz cihaz desteği:**  
Zayıf mobil ağlarda bile düşük kaliteli ama akıcı izleme mümkündür.

✅ **Otomatik kalite seçimi:**  
Kullanıcı hiçbir şey yapmadan en iyi deneyimi alır.

---

## ⚠️ 6. ABR’nin Zorlukları

❌ Kalite geçişleri fark edilebilir (ani çözünürlük değişimi)  
❌ Ölçüm hatası varsa kalite yanlış seçilebilir  
❌ Kodlama ve depolama maliyeti yüksektir (her kalite ayrı dosya!)  
❌ CDN tarafında daha fazla dosya yönetimi gerekir

---

## 💻 7. ABR Protokolleri

|Protokol|Manifest Türü|ABR Desteği|
|---|---|---|
|**HLS** (Apple)|`.m3u8`|✔️|
|**MPEG-DASH**|`.mpd`|✔️|
|**CMAF**|`.mpd` / `.m3u8`|✔️ (ortak format)|
|**Smooth Streaming**|`.ismc`|Eski, az kullanılır|

---

## 🔄 8. Adaptif Akış Senaryosu

```
Başlangıç: 480p (1000 kbps)
↓ Ağ yavaşladı
Geçiş: 240p (500 kbps)
↓ Ağ düzeldi
Geçiş: 720p (2000 kbps)
↓ Buffer doldu
Geçiş: 1080p (4000 kbps)
```

Bu döngü, player’ın içindeki **ABR algoritması** tarafından sürekli yürütülür.

---

## 🧮 9. Pratik Örnek – FFmpeg ile ABR Seti Üretme

```bash
ffmpeg -i input.mp4 \
  -map 0:v -map 0:a -b:v:0 500k  -s:v:0 426x240  -hls_playlist_type vod -hls_segment_filename 240p_%03d.ts 240p.m3u8 \
  -map 0:v -map 0:a -b:v:1 1000k -s:v:1 854x480  -hls_segment_filename 480p_%03d.ts 480p.m3u8 \
  -map 0:v -map 0:a -b:v:2 2000k -s:v:2 1280x720 -hls_segment_filename 720p_%03d.ts 720p.m3u8
```

Sonuçta:

- 3 farklı kalite için segment + manifest dosyaları üretilir.
- Bu alt playlist’leri bir **master playlist (manifest)** içine koyarsın (yukarıdaki `.m3u8` örneği gibi).    
