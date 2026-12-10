# Complete The Bricks · set verisi

Complete The Bricks uygulamasının indirdiği set parça listeleri. Her set için bir dosya: `sets/<set_num>.json`
(ör. `sets/76429-1.json`). Uygulama bir set Setlerim'e eklendiğinde dosyayı bir kez indirir ve cihazda saklar.

Dosyalar uygulama reposundaki `scripts/build-data.mjs` ile üretilir:

```bash
npm run build-data -- --download --all-sets   # build/sets/ altına yazar
```

Sonra `build/sets/` içeriği bu repodaki `sets/` klasörüne kopyalanıp commit edilir.

## Biçim

```jsonc
{
  "v": 1, "set_num": "76429-1", "name": "Talking Sorting Hat", "inventory_version": 1,
  "parts": [{ "p": "3001", "c": 0, "q": 4, "s": 1, "n": "Brick 2 x 4", "k": 11, "i": "parts/…jpg" }],
  //         part_num, color_id, adet, yedek mi, ad, part_cat_id, görsel yolu (cdn.rebrickable.com/media/ sonrası)
  "sections": [ … ]   // yalnızca elle bölüm verisi hazırlanmış setlerde
}
```

## Kaynak ve atıf

Set, parça ve renk verisi [Rebrickable](https://rebrickable.com/downloads/) CSV dosyalarından türetilmiştir.
Bu repoda görsel yoktur; görseller Rebrickable'ın sunucusundan yüklenir.
Bölüm (`sections`) verisi bu projede talimat kitapçıklarından elle hazırlanmıştır.

LEGO® LEGO Group'un ticari markasıdır; bu proje LEGO Group ile bağlantılı değildir ve onun tarafından desteklenmez.
