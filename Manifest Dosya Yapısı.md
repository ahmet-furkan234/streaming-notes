
## 🎬 1. **HLS (HTTP Live Streaming)** — _Apple tarafından geliştirilen protokol_

### 📁 Manifest dosyası uzantısı: `.m3u8`

(M3U formatının UTF-8 destekli hali)

HLS’te **iki seviye manifest** vardır:

---

### 🔸 A) Master Playlist (Ana Liste)

Birden fazla kalite (bitrate) varsa bu dosya onları tanımlar.

**Örnek: `index.m3u8`**

```m3u8
#EXTM3U
#EXT-X-VERSION:3

#EXT-X-STREAM-INF:BANDWIDTH=800000,RESOLUTION=640x360
video_360p.m3u8

#EXT-X-STREAM-INF:BANDWIDTH=1400000,RESOLUTION=1280x720
video_720p.m3u8

#EXT-X-STREAM-INF:BANDWIDTH=2800000,RESOLUTION=1920x1080
video_1080p.m3u8
```

🧠 Açıklama:

- `BANDWIDTH` → bitrate değeri (kbps cinsinden)
- `RESOLUTION` → video çözünürlüğü
- Her satırda başka bir alt playlist’e (yani kaliteye) yönlendirme vardır.

---

### 🔸 B) Media Playlist (Alt Liste)

Bu dosya, **tek bir kaliteye ait segment (chunk) listesini** içerir.

**Örnek: `video_720p.m3u8`**

```m3u8
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-TARGETDURATION:10
#EXT-X-MEDIA-SEQUENCE:0

#EXTINF:10.0,
segment_001.ts
#EXTINF:10.0,
segment_002.ts
#EXTINF:10.0,
segment_003.ts
#EXTINF:10.0,
segment_004.ts

#EXT-X-ENDLIST
```

🧠 Açıklama:

- `#EXTINF` → her segmentin süresi (saniye)
- `segment_001.ts` → video parçaları
- `#EXT-X-ENDLIST` → video tamamlandı demektir  
    (canlı yayınsa bu satır **olmaz**, çünkü liste sürekli güncellenir)

---

## ⚙️ 2. **MPEG-DASH (Dynamic Adaptive Streaming over HTTP)**

### 📁 Manifest dosyası uzantısı: `.mpd`

(“Media Presentation Description” kısaltması)

MPEG-DASH tamamen **XML tabanlıdır**.

**Örnek: `manifest.mpd`**

```xml
<MPD xmlns="urn:mpeg:dash:schema:mpd:2011"
     type="static"
     mediaPresentationDuration="PT60S"
     minBufferTime="PT2S"
     profiles="urn:mpeg:dash:profile:isoff-main:2011">

  <Period>
    <AdaptationSet mimeType="video/mp4" segmentAlignment="true">
      <Representation id="360p" bandwidth="800000" width="640" height="360">
        <BaseURL>360p/</BaseURL>
        <SegmentList timescale="1" duration="10">
          <SegmentURL media="segment_001.mp4"/>
          <SegmentURL media="segment_002.mp4"/>
          <SegmentURL media="segment_003.mp4"/>
        </SegmentList>
      </Representation>

      <Representation id="720p" bandwidth="1400000" width="1280" height="720">
        <BaseURL>720p/</BaseURL>
        <SegmentList timescale="1" duration="10">
          <SegmentURL media="segment_001.mp4"/>
          <SegmentURL media="segment_002.mp4"/>
          <SegmentURL media="segment_003.mp4"/>
        </SegmentList>
      </Representation>
    </AdaptationSet>
  </Period>
</MPD>
```

🧠 Açıklama:

- `<Representation>` → her biri farklı kalite veya bitrate’i temsil eder.
- `<SegmentList>` → o kaliteye ait segmentlerin listesini içerir.
- `timescale` ve `duration` → segment süresini belirler.

MPEG-DASH, HLS’e göre:

- Daha **standart**,
- Daha **esnek**,
- Ama **XML** tabanlı olduğu için okunması daha karmaşıktır.

---

## 💠 3. **Microsoft Smooth Streaming (Eski Sistem)**

### 📁 Manifest dosyası uzantısı: `.ism` veya `.ismc`

Bu protokol artık çok yaygın kullanılmıyor, ama tarihsel olarak önemli.

**Örnek: `Manifest.ismc`**

```xml
<SmoothStreamingMedia MajorVersion="2" MinorVersion="0" Duration="600000000">
  <StreamIndex Type="video" Name="video" Chunks="3" QualityLevels="2">
    <QualityLevel Index="0" Bitrate="800000" MaxWidth="640" MaxHeight="360" />
    <QualityLevel Index="1" Bitrate="1400000" MaxWidth="1280" MaxHeight="720" />
    <c t="0" d="10000000" />
    <c t="10000000" d="10000000" />
    <c t="20000000" d="10000000" />
  </StreamIndex>
</SmoothStreamingMedia>
```

🧠 Açıklama:

- `c` elementleri chunk’ları (segmentleri) temsil eder.
- Her `QualityLevel` farklı bitrate veya çözünürlüğü temsil eder.

Bu sistem **Silverlight** döneminde popülerdi ama artık yerini **HLS** ve **DASH** aldı.

---

## 🧾 Özet Tablo

|Özellik|**HLS (.m3u8)**|**MPEG-DASH (.mpd)**|**Smooth Streaming (.ism)**|
|---|---|---|---|
|Format|Metin (M3U8)|XML|XML|
|Geliştirici|Apple|MPEG Group|Microsoft|
|Segment Formatı|`.ts` veya `.mp4`|`.mp4` (ISO BMFF)|`.ismv`|
|Uyumluluk|Safari, iOS, Android, çoğu player|Chrome, Firefox, Edge, Android|Eski Windows ortamları|
|Adaptif Kalite|✔️|✔️|✔️|
|Canlı Yayın Desteği|✔️|✔️|⚠️ Sınırlı|
|Günümüzdeki Kullanım|⭐ En yaygın|⭐ Yaygın ve modern|❌ Artık kullanılmıyor|
