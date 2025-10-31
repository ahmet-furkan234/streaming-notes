
```
/upload         → Videoyu yükleme
/chunk/:id      → Videoyu HLS'e (chunk'lara) dönüştürme
/manifest/:id   → Manifest (.m3u8) dosyasını getirme
/stream/:id     → Chunk dosyalarını (segmentleri) sunma
```

Her endpoint kendi sorumluluğuna sahip olacak.  
FFmpeg kullanıyoruz, veri klasörleriyle mantığı ayrıştırıyoruz.

---

## 📁 Klasör Yapısı

```
video-streaming/
│
├── server.js
├── routes/
│   ├── upload.js
│   ├── chunk.js
│   ├── manifest.js
│   └── stream.js
├── utils/
│   ├── ffmpeg-helper.js
│   └── file-helper.js
├── uploads/        (yüklenen orijinal dosyalar)
└── videos/         (HLS segmentleri ve manifestler)
```

---

## 1️⃣ server.js – Ana yapı

```js
// server.js
import express from "express";
import dotenv from "dotenv";
import uploadRouter from "./routes/upload.js";
import chunkRouter from "./routes/chunk.js";
import manifestRouter from "./routes/manifest.js";
import streamRouter from "./routes/stream.js";
import fs from "fs-extra";

dotenv.config();

const app = express();
const PORT = process.env.PORT || 3000;

// Ortak klasörler
await fs.ensureDir("uploads");
await fs.ensureDir("videos");

app.use(express.json());

// Router’lar
app.use("/upload", uploadRouter);
app.use("/chunk", chunkRouter);
app.use("/manifest", manifestRouter);
app.use("/stream", streamRouter);

// Basit test
app.get("/", (req, res) => {
  res.send(`<h2>Video Streaming API</h2>
  <ul>
    <li>POST /upload → Video yükleme</li>
    <li>POST /chunk/:id → Video HLS segmentlere dönüştürme</li>
    <li>GET /manifest/:id → Manifest (.m3u8) dosyası</li>
    <li>GET /stream/:id/:segment → Segment (.ts) dosyası</li>
  </ul>`);
});

app.listen(PORT, () => console.log(`✅ Server running on port ${PORT}`));
```

---

## 2️⃣ routes/upload.js – Yükleme endpointi

```js
// routes/upload.js
import express from "express";
import multer from "multer";
import path from "path";
import fs from "fs-extra";
import { v4 as uuidv4 } from "uuid";

const router = express.Router();

const storage = multer.diskStorage({
  destination: (req, file, cb) => cb(null, "uploads"),
  filename: (req, file, cb) => cb(null, `${Date.now()}-${file.originalname}`)
});

const upload = multer({ storage });

// POST /upload
router.post("/", upload.single("video"), async (req, res) => {
  if (!req.file) return res.status(400).json({ error: "No video uploaded" });

  const videoId = uuidv4();
  const videoDir = path.resolve("videos", videoId);
  await fs.ensureDir(videoDir);

  await fs.move(req.file.path, path.join(videoDir, "source.mp4"));

  res.json({
    message: "Video uploaded successfully",
    videoId
  });
});

export default router;
```

---

## 3️⃣ routes/chunk.js – Video’yu parçalara ayırma (HLS segmentleme)

```js
// routes/chunk.js
import express from "express";
import path from "path";
import fs from "fs-extra";
import { runFFmpeg } from "../utils/ffmpeg-helper.js";

const router = express.Router();

// POST /chunk/:id
router.post("/:id", async (req, res) => {
  const videoId = req.params.id;
  const videoDir = path.resolve("videos", videoId);
  const inputFile = path.join(videoDir, "source.mp4");

  if (!await fs.pathExists(inputFile)) {
    return res.status(404).json({ error: "Video not found" });
  }

  const outputDir = path.join(videoDir, "hls");
  await fs.ensureDir(outputDir);

  const playlistPath = path.join(outputDir, "index.m3u8");

  const cmd = `ffmpeg -y -i "${inputFile}" -c:v libx264 -preset veryfast -crf 23 -c:a aac -b:a 128k \
    -hls_time 6 -hls_list_size 0 -hls_segment_filename "${outputDir}/segment_%03d.ts" "${playlistPath}"`;

  try {
    await runFFmpeg(cmd);
    res.json({
      message: "Video chunking complete",
      manifestUrl: `/manifest/${videoId}`
    });
  } catch (error) {
    res.status(500).json({ error: "Chunking failed", details: error.stderr });
  }
});

export default router;
```

---

## 4️⃣ routes/manifest.js – Manifest dosyasını sunma

```js
// routes/manifest.js
import express from "express";
import path from "path";
import fs from "fs-extra";

const router = express.Router();

// GET /manifest/:id
router.get("/:id", async (req, res) => {
  const videoId = req.params.id;
  const manifestPath = path.resolve("videos", videoId, "hls", "index.m3u8");

  if (!await fs.pathExists(manifestPath)) {
    return res.status(404).send("Manifest not found");
  }

  res.setHeader("Content-Type", "application/vnd.apple.mpegurl");
  fs.createReadStream(manifestPath).pipe(res);
});

export default router;
```

---

## 5️⃣ routes/stream.js – Segment (.ts) dosyalarını sunma

```js
// routes/stream.js
import express from "express";
import path from "path";
import fs from "fs-extra";

const router = express.Router();

// GET /stream/:id/:segment
router.get("/:id/:segment", async (req, res) => {
  const { id, segment } = req.params;
  const segmentPath = path.resolve("videos", id, "hls", segment);

  if (!await fs.pathExists(segmentPath)) {
    return res.status(404).send("Segment not found");
  }

  res.setHeader("Content-Type", "video/MP2T");
  fs.createReadStream(segmentPath).pipe(res);
});

export default router;
```

---

## 6️⃣ utils/ffmpeg-helper.js – FFmpeg komutlarını yönetme

```js
// utils/ffmpeg-helper.js
import { exec } from "child_process";

export function runFFmpeg(command) {
  return new Promise((resolve, reject) => {
    exec(command, { maxBuffer: 1024 * 1024 * 50 }, (err, stdout, stderr) => {
      if (err) return reject({ err, stderr });
      resolve({ stdout, stderr });
    });
  });
}
```

---

# 🧠 Çalışma Akışı

1. **Video yükle:**  
    `POST /upload`  
    → `{ "videoId": "1234-uuid" }` döner.
2. **Segment oluştur:**  
    `POST /chunk/1234-uuid`  
    → `videos/1234-uuid/hls/` içine `index.m3u8` + `segment_001.ts` dosyaları oluşur.
3. **Manifest al:**  
    `GET /manifest/1234-uuid`  
    → `.m3u8` dosyasını döner.
4. **Player tarafı (örnek):**
    ```html
    <video id="player" controls width="720"></video>
    <script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
    <script>
      const video = document.getElementById('player');
      const url = "http://localhost:3000/manifest/1234-uuid";
      const hls = new Hls();
      hls.loadSource(url);
      hls.attachMedia(video);
    </script>
    ```

---

# ⚙️ Artıları

- Her işlem ayrı endpoint → mikroservis mantığı.
- Hata yönetimi kolay.
- Daha sonra kolayca **queue**, **DRM**, **CDN upload**, **ABR profile** eklenebilir.
