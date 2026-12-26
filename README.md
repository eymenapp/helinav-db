# HeliNav TR veri paketleri

HeliNav TR uygulamasının indirdiği veri paketleri. Uygulama `manifest.json` dosyasını okur, yeni sürümü olan paketleri indirir; her paketin boyutu ve SHA-256 özeti denetlenir.

| Dosya | İçerik |
|---|---|
| `manifest.json` | paket listesi, sürüm, yürürlük tarihi, boyut, SHA-256 |
| `*.json.gz` | her katman ayrı paket (gzip JSON) |
| `helinav-veri.hndb` | bütün paketler tek dosyada, internetsiz kurulum için |
| `notam.json` + `notam.json.gz` | NOTAM paketi; AIRAC'tan bağımsız, daha sık yenilenir (uygulama açılışta ve 30 dakikada bir denetler) |

**Kaynaklar**
- Meydan, seyrüsefer, ATS yolları, sahalar: AIP Türkiye (EAD Basic) verisinden derlenmiştir.
- SID / STAR / IAC: yayımlanmış kartlardan okunan sayılar (koordinat, baş, mesafe, irtifa) ve yeniden yazılmış Türkçe metin; çizimi uygulama hesaplar. Resmî kart değildir.
- NOTAM: EAD Basic Area PIB (LTAA Ankara FIR + LTBB İstanbul FIR) © EUROCONTROL, ticari olmayan kullanım. Kişisel irtibat bilgileri (ad, cep telefonu) çıkarılmıştır. EAD Basic operasyonel veri tabanına bağlı değildir; eksik veya gecikmeli olabilir. Meydan NOTAM'ları bu pakette yoktur.
- Engeller ve enerji hatları: © OpenStreetMap katkıcıları, ODbL 1.0 (https://www.openstreetmap.org/copyright). Gönüllü verisidir, eksiktir.

**Uyarı:** Onaylı uçuş aracı değildir; yalnız eğitim ve planlama içindir, uçuşta kullanılmaz. Uçuşta yürürlükteki AIP, NOTAM ve resmî kaynaklar esastır.
