
# 🎬 1️⃣ Upload tamamlandı

- Endpoint: `POST /upload`
- Ne oluyor:
    - Kullanıcı video dosyasını yüklüyor (`video` form field name).
    - Server `videos/<videoId>/source.mp4` olarak kaydediyor.
    - Response: `{ videoId: "<uuid>" }`
        > Örnek: `{ videoId: "123e4567-e89b-12d3-a456-426614174000" }`

Bu noktada **video hâlâ ham haliyle** duruyor. HLS segmentleri yok, manifest yok.

---

# 🎬 2️⃣ Video’yu chunk’lara (HLS segmentlere) dönüştürme

- Endpoint: `POST /chunk/:id`
- Kullanıcının yapması gereken:
    1. Upload sonrası gelen `videoId`’yi al.
    2. `POST /chunk/<videoId>` isteği at.  
        Örnek:
        ```bash
        curl -X POST http://localhost:3000/chunk/123e4567-e89b-12d3-a456-426614174000
        ```
    3. Server:
        - `source.mp4` dosyasını alır.
        - FFmpeg ile segmentler üretir:
            - `segment_000.ts`, `segment_001.ts` …
            - `index.m3u8` manifest dosyası
        - Segmentler `videos/<videoId>/hls/` içine kaydedilir.
    4. Response: `{ message: "Video chunking complete", manifestUrl: "/manifest/<videoId>" }`   

> Bu noktada video artık **stream edilebilir HLS formatında**.

---

# 🎬 3️⃣ Manifest dosyasını alma ve oynatma

- Endpoint: `GET /manifest/:id`
- Kullanıcının yapması gereken:
    1. `manifestUrl` ile tarayıcı veya player (hls.js) çağrısı yap.
    2. Örnek frontend (basit HTML + JS):
        ```html
        <video id="player" controls width="720"></video>
        <script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
        <script>
          const video = document.getElementById('player');
          const url = "http://localhost:3000/manifest/123e4567-e89b-12d3-a456-426614174000";
          const hls = new Hls();
          hls.loadSource(url);
          hls.attachMedia(video);
        </script>
        ```
- Player manifest’i okuyup **segmentleri (`.ts`) otomatik olarak indirir ve oynatır**.

---

# 🎬 4️⃣ Segmentleri sunma (backend tarafı)

- Endpoint: `GET /stream/:id/:segment`
- Kullanıcı direkt çağırmasa bile **HLS player otomatik olarak bu endpoint’e istek atar**.
    - Örnek manifest içeriği:
        ```
        #EXTM3U
        #EXT-X-VERSION:3
        #EXT-X-TARGETDURATION:6
        #EXTINF:6.000,
        /stream/123e4567-e89b-12d3-a456-426614174000/segment_000.ts
        #EXTINF:6.000,
        /stream/123e4567-e89b-12d3-a456-426614174000/segment_001.ts
        #EXT-X-ENDLIST
        ```
- Yani kullanıcı **sadece manifest URL’i** ile video oynatabilir; segmentler arka planda fetch edilir.

---

# 🎯 Özet Kullanıcı Akışı

1. **Upload video** → `/upload` → videoId al.
2. **Chunk oluştur (HLS)** → `/chunk/:videoId` → manifest hazır.
3. **Player’a manifest URL ver** → `/manifest/:videoId` → video oynar, segmentler otomatik alınır.
