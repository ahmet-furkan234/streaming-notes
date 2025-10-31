
**Video streaming**, bir videonun tamamını indirmeden, **parça parça (stream halinde)** izlenebilmesini sağlayan teknolojidir.  
Yani video dosyası kullanıcıya **küçük veri paketleri (chunk)** şeklinde gönderilir;  
video yüklenmeye devam ederken oynatma hemen başlar.

🧠 **Basit tanım:**

> Video streaming = Videoyu tamamını indirmeden anlık olarak izleyebilmek.

---

## ⚙️ 2. Nasıl Çalışır?

Video akışı üç temel aşamadan oluşur:

### 🧩 1. **Encoding (Kodlama)**

Video dosyası önce bir codec (ör. H.264, H.265, VP9) ile **sıkıştırılır**  
ve **streaming’e uygun küçük paketlere (chunk)** bölünür.

### 🌍 2. **Distribution (Dağıtım)**

Video sunucusu (ör. Nginx, Node.js, CDN) bu parçaları HTTP üzerinden kullanıcıya gönderir.  
Bu genelde **HTTP-based streaming protokolleri** ile yapılır:

- HLS (HTTP Live Streaming)
- MPEG-DASH
- HDS (HTTP Dynamic Streaming)
- Smooth Streaming

### ▶️ 3. **Playback (Oynatma)**

Tarayıcı veya medya oynatıcı (ör. HTML5 `<video>` etiketi, VLC, mobil player) gelen parçaları sırayla oynatır.  
Bu sırada video **önbelleğe (buffer)** alınır, böylece internet dalgalansa bile kesintisiz oynatma sağlanır.

---

## 📦 3. Streaming Türleri

|Tür|Açıklama|Örnek|
|---|---|---|
|**Progressive Download**|Video indirilirken oynatılır, ama aslında dosya tamamen iniyor.|YouTube’un eski sürümleri|
|**Adaptive Bitrate Streaming (ABR)**|Kullanıcının internet hızına göre kalite otomatik değişir.|YouTube, Netflix, Twitch|
|**Live Streaming**|Gerçek zamanlı yayın akışı.|Twitch, Instagram Live, YouTube Live|

---

## 🌐 4. En Yaygın Protokoller

|Protokol|Açıklama|Kullanım Alanı|
|---|---|---|
|**HLS (HTTP Live Streaming)**|Apple tarafından geliştirilmiş, `.m3u8` uzantılı playlist’ler kullanır.|En yaygın web streaming yöntemi|
|**MPEG-DASH**|Açık standarttır, tarayıcı uyumu yüksek.|Web tabanlı oynatıcılar|
|**RTMP (Real-Time Messaging Protocol)**|Eski Flash tabanlı ama hâlâ canlı yayın girişinde (input) kullanılır.|OBS → RTMP → Sunucu|
|**WebRTC**|Gerçek zamanlı P2P medya iletimi sağlar.|Görüntülü sohbet, canlı yayınlar|

---

## 💡 5. Streaming’in Dosya Aktarımına Göre Farkı

|Özellik|Dosya İndirme|Streaming|
|---|---|---|
|**Çalışma Şekli**|Tüm dosya indirilir, sonra oynar|Veri gelir gelmez oynar|
|**Bekleme Süresi**|Uzun|Çok kısa|
|**Bellek Kullanımı**|Tüm video RAM veya disk’te|Sadece buffer’daki parça tutulur|
|**Gerçek Zamanlılık**|Yok|Var|
|**Veri Aktarımı**|Sabit hızda|Dinamik, bağlantıya göre değişir|

---

## 🔄 6. Streaming’de Kullanılan Temel Kavramlar

|Kavram|Açıklama|
|---|---|
|**Chunk / Segment**|Video dosyasının küçük parçaları (genelde 2–10 saniyelik)|
|**Manifest File (Playlist)**|`.m3u8` veya `.mpd` uzantılı dosya; oynatıcıya hangi segmentlerin nerede olduğunu söyler.|
|**Buffer**|Gelen video parçalarının geçici olarak tutulduğu bellek alanı|
|**Bitrate**|Video kalitesini belirler (yüksek bitrate = yüksek kalite ama daha fazla veri)|

---

## 🧠 7. Node.js Tarafında Video Streaming (Basit Örnek)

```js
import fs from "fs";
import http from "http";

const server = http.createServer((req, res) => {
  const range = req.headers.range;
  if (!range) {
    res.writeHead(400, { "Content-Type": "text/plain" });
    return res.end("Range header required");
  }

  const videoPath = "./video.mp4";
  const videoSize = fs.statSync(videoPath).size;

  const CHUNK_SIZE = 10 ** 6; // 1MB
  const start = Number(range.replace(/\D/g, ""));
  const end = Math.min(start + CHUNK_SIZE, videoSize - 1);

  const contentLength = end - start + 1;
  const headers = {
    "Content-Range": `bytes ${start}-${end}/${videoSize}`,
    "Accept-Ranges": "bytes",
    "Content-Length": contentLength,
    "Content-Type": "video/mp4",
  };

  res.writeHead(206, headers);
  const stream = fs.createReadStream(videoPath, { start, end });
  stream.pipe(res);
});

server.listen(3000, () => console.log("Server running on port 3000"));
```

🔍 **Açıklama:**

- Tarayıcı, video oynatırken `Range` başlığıyla sadece **istenen byte aralığını** ister.
- Sunucu bu aralığı okur (`fs.createReadStream` ile) ve sadece o kısmı gönderir.
- Tarayıcı gelen parçaları sırayla oynatarak akıcı video sağlar.  
    Bu, **progressive streaming** mantığına örnektir.

---

## 🧩 8. Gerçek Zamanlı Streaming (Live) Nasıl Çalışır?

Canlı yayınlarda (ör. Twitch, YouTube Live):

1. Yayıncı **OBS** gibi bir araçla **RTMP protokolü** üzerinden videoyu sunucuya gönderir.
2. Sunucu (ör. Nginx RTMP modülü, Wowza, Media Server) bu videoyu alır, HLS veya DASH’e çevirir.
3. İzleyicilere **HLS / DASH segmentleri** halinde dağıtır.
4. Tarayıcı tarafı `.m3u8` dosyasına bakarak segmentleri sırayla indirir ve oynatır.

---

## 📺 9. Modern Video Streaming’de Ekstra Teknolojiler

|Teknoloji|Açıklama|
|---|---|
|**CDN (Content Delivery Network)**|Videoyu coğrafi olarak en yakın sunucudan gönderir, gecikmeyi azaltır.|
|**Adaptive Bitrate (ABR)**|İnternet hızına göre kaliteyi dinamik olarak düşürür veya artırır.|
|**DRM (Digital Rights Management)**|İçeriğin kopyalanmasını veya izinsiz dağıtımını önler.|
|**Edge Caching**|Popüler segmentler uç sunucularda saklanır, yük dağıtılır.|

---

## 🚀 10. Sonuç

Video streaming, modern internetin en büyük yapı taşlarından biridir.  
Özellikle büyük dosyalar veya canlı yayınlar için **stream tabanlı veri aktarımı**,  
performans, hız ve kullanıcı deneyimi açısından vazgeçilmezdir.
