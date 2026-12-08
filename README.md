# 🗂️ Kelime Kartları — Çok Dilli Akıllı Tekrar

Tarayıcıda çalışan, kurulum gerektirmeyen, çevrimdışı kullanılabilen kelime kartı uygulaması.
Aralıklı tekrar (Leitner kutuları) ile kelimeleri ne zaman tekrar etmen gerektiğini kendisi hesaplar.

**Canlı sürüm:** https://kelime-kartlari.github.io/

## Özellikler

- **11 dil**, istediğin iki dil arasında çalışma: Türkçe, English, Deutsch, Français, Español, Italiano, Русский, العربية, 日本語, 한국어, 中文
- **Aralıklı tekrar:** Tekrar / Zor / İyi / Kolay puanlarına göre 1, 3, 5, 10, 21, 45 günlük aralıklar; 6. kutuya ulaşan kart "öğrenildi" sayılır
- **İki çalışma modu:** kart çevirme veya karşılığını yazarak cevaplama (yazım hatalarına karşı benzerlik puanı)
- **Ses:** hedef dilde seslendirme ve mikrofonla telaffuz testi (tarayıcı destekliyorsa)
- **Kaydırma:** sağa kaydır = bildim, sola kaydır = bilemedim
- **Desteler**, günlük yeni kart limiti, seri (streak) ve 7 günlük istatistik
- **Türkçe / İngilizce arayüz**, açık / koyu tema
- **PWA:** ana ekrana eklenebilir, internet olmadan da çalışır

## Kullanım

1. Siteyi aç; telefonda tarayıcı menüsünden **"Ana ekrana ekle"** ile uygulama gibi kurabilirsin.
2. Üstten **anadil** ve **hedef dil** seç.
3. ⚙️ menüsünden tek tek kelime ekle ya da CSV / JSON paketi içe aktar.

### Klavye kısayolları

| Tuş | İşlev |
|---|---|
| Boşluk / Enter | Kartı çevir |
| 1 · 2 · 3 · 4 | Tekrar · Zor · İyi · Kolay |
| ← / → | Bilemedim / Bildim |
| Ctrl + Z | Son puanı geri al |
| Esc | Pencereyi kapat |

## Kelime paketi hazırlama

### CSV

Her satır bir kart. Sütunlar sırasıyla:

```
anadil ; hedef ; deste ; okunuş ; örnek cümle
```

Ayraç olarak `;`, sekme veya `,` kullanılabilir. İlk 2 sütun zorunlu, diğerleri isteğe bağlı.
Kartlar o an seçili dil çiftine eklenir.

```csv
anadil;hedef;deste;okunuş;örnek
Elma;Apple;Meyveler;/ˈæp.əl/;I eat an apple every day.
Armut;Pear;Meyveler;;
```

### JSON

Birden fazla dili aynı anda taşıyan paketler için:

```json
[
  {
    "deck": "Meyveler",
    "translations": {
      "tr-TR": "Elma",
      "en-US": { "word": "Apple", "phonetic": "/ˈæp.əl/", "example": "I eat an apple every day." },
      "de-DE": "Apfel"
    }
  }
]
```

Dil kodları: `tr-TR`, `en-US`, `de-DE`, `fr-FR`, `es-ES`, `it-IT`, `ru-RU`, `ar-SA`, `ja-JP`, `ko-KR`, `zh-CN`

## Verilerin nerede?

Bütün kelimeler, ilerleme ve ayarlar **yalnızca kendi tarayıcında** (localStorage) tutulur; hiçbir sunucuya gönderilmez.
Bu yüzden:

- Tarayıcı verilerini silersen ilerlemen de silinir.
- Başka cihaza geçmek için ⚙️ → **Tam yedek indir** ile yedek alıp diğer cihazda **İçeri aktar** ile yükle.
- Uygulama 7 gün yedek alınmadığında uyarır.

## Dosya yapısı

```
index.html      Uygulamanın tamamı (HTML + CSS + JS, tek dosya)
manifest.json   PWA tanımı (ad, ikonlar, tema rengi)
sw.js           Service worker — çevrimdışı çalışma için önbellek
icon-192.png    Uygulama ikonu
icon-512.png    Uygulama ikonu (büyük / maskable)
```

Derleme adımı yok. Yerelde denemek için klasörde basit bir sunucu açman yeterli:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

(Service worker `file://` üzerinden çalışmaz; uygulamanın geri kalanı çalışır.)

## Lisans

[MIT](LICENSE)
