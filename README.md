# HeliNav TR veri paketleri

HeliNav TR uygulamasının indirdiği veri paketleri. Uygulama `manifest.json` dosyasını okur, yeni sürümü olan paketleri indirir; her paketin boyutu ve SHA-256 özeti denetlenir.

| Dosya | İçerik |
|---|---|
| `manifest.json` | paket listesi, sürüm, yürürlük tarihi, boyut, SHA-256 |
| `*.json.gz` | her katman ayrı paket (gzip JSON) |
| `helinav-veri.hndb` | bütün paketler tek dosyada, internetsiz kurulum için |

**Kaynaklar**
- Meydan, seyrüsefer, ATS yolları, sahalar: AIP Türkiye (EAD Basic) verisinden derlenmiştir.
- SID / STAR / IAC: yayımlanmış kartlardan HeliNav TR tarafından yeniden çizilmiş çizim verisi ve yeniden yazılmış Türkçe metin. Resmî kart değildir.
- Engeller ve enerji hatları: © OpenStreetMap katkıcıları, ODbL 1.0 (https://www.openstreetmap.org/copyright). Gönüllü verisidir, eksiktir.

**Uyarı:** Yalnız durumsal farkındalık içindir. Birincil seyrüsefer aracı değildir; uçuşta yürürlükteki AIP, NOTAM ve resmî kaynaklar esastır.
