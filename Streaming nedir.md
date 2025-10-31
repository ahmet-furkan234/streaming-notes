**Stream**, büyük miktarda veriyi **tamamı yüklenmeden**, **parça parça (chunk)** işleyebilmemizi sağlayan bir yapıdır.

Normalde dosya, ağ isteği veya veri tabanı işlemlerinde:

- Tüm veri belleğe alınır (örneğin `fs.readFile()` tüm dosyayı RAM’e yükler),
- Daha sonra işlenir.

Ama **Stream** yaklaşımında:

- Veri **küçük parçalar** halinde (chunk) okunur veya yazılır,
- Bellek tasarrufu sağlar,
- Özellikle **büyük dosyalar**, **video akışı**, **veri transferi** gibi durumlarda performansı ciddi artırır.

🧠 **Kısaca:**

> Stream = Büyük veriyi küçük küçük (chunk chunk) okuyup/yazma işlemi.