# Kanepe davulu

Kanepeni ve minderlerini kamera ve mikrofonla dokuz parçalı bir metal bateriye çeviren tarayıcı aracı. Kurulum gerektirmez, tek dosyadır: `index.html`.

**Çal:** https://sycrob.github.io/kanepe-davulu/

## Kullanım

1. Kamerayı kanepeyi, bagetleri ve ayaklarını görecek şekilde sabitle.
2. Kablolu kulaklık tak. Hoparlörün sesi mikrofona dönerse kendi kendine vuruş başlatır.
3. "Kamerayı ve mikrofonu aç"a bas.
4. "Bölgeleri taşı" ile pedleri minderlerin üstüne yerleştir.
5. "Vuruşlarımı öğret" ile her bölgeye altı kez vur.

Pedler dokunarak ya da klavyeyle de çalınır: Q, P, A, G, L, F, J, C, M.

## Nasıl çalışır

- **Zamanlama:** Mikrofondaki ani ses yükselişi vuruşu ve şiddetini belirler.
- **Bölge:** Kameranın ardışık kareleri arasındaki fark, vuruşun hangi bölgede olduğunu gösterir.
- **Öğretme:** Hareket ve ses örnekleri saklanır, yeni vuruş en benzer örneklerle eşlenir.
- **Sesler:** Davullar tarayıcıda üretilir. Her bölgeye kendi ses dosyanı yükleyebilirsin.

Görüntü ve ses kaydedilmez, bir sunucuya gönderilmez. Ayarlar ve öğretilen örnekler yalnızca tarayıcında saklanır.

## Yerelde çalıştırma

```
python3 -m http.server 8000
```

Ardından http://localhost:8000 adresini aç. Kamera ve mikrofon yalnızca `localhost` ya da HTTPS üzerinde çalışır.

## Sınırlar

Hızlı pasajlarda, loş ışıkta ve aynı anda gelen vuruşlarda hata yapabilir. "Kamerayı bekleme" süresi isabeti artırır ama gecikmeyi de artırır.
