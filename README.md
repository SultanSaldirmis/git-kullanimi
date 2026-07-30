# Günün Sözü

Butona bastıkça rastgele bir söz gösteren, tek dosyalık basit bir web sitesi.
Bu proje, GitHub dersinde branch/commit/Pull Request/merge akışını canlı olarak
denemek için hazırlandı.

## Nasıl çalıştırılır?
`index.html` dosyasını herhangi bir tarayıcıda aç. Kurulum gerekmez.

## Kendi katkını eklemek istersen
1. Yeni bir branch aç: `git checkout -b feature/yeni-soz`
2. `index.html` içindeki `sozler` listesine kendi sözünü bir satır olarak ekle:
   ```js
   { soz: "Kendi sözün buraya", yazar: "Senin adın" },
   ```
3. Commit'le: `git add -A && git commit -m "feature/yeni-soz: kendi sözümü ekledim"`
4. GitHub'a gönder ve bir Pull Request aç.
