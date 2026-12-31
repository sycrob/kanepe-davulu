# Kanepe davulu

Kanepeni ve minderlerini kamerayla dokuz parçalı bir metal bateriye çeviren tarayıcı aracı. Kurulum gerektirmez, tek dosyadır: `index.html`.

**Çal:** https://sycrob.github.io/kanepe-davulu/

## Kullanım

1. Kamerayı kanepeyi, bagetleri ve ayaklarını görecek şekilde sabitle.
2. "Kamerayı aç"a bas.
3. "Bölgeleri taşı" ile pedleri minderlerin üstüne yerleştir.
4. Yukarıdan aşağı, net ve kısa vur. Vuruş kaçarsa hassasiyeti artır, boşuna çalarsa azalt.

Pedler dokunarak ya da klavyeyle de çalınır: Q, P, A, G, L, F, J, C, M.

## Nasıl çalışır

- **Vuruş:** Kameranın ardışık kareleri karşılaştırılır. Bir bölgede aşağı inen hareket durunca ya da geri dönünce davul çalar.
- **Şiddet:** Hareketin büyüklüğünden tahmin edilir.
- **Sesler:** Davullar tarayıcıda üretilir. Her bölgeye kendi ses dosyanı yükleyebilirsin.

Mikrofon kullanılmaz. Görüntü kaydedilmez, bir sunucuya gönderilmez. Ayarlar yalnızca tarayıcında saklanır.

## Yerelde çalıştırma

```
python3 -m http.server 8000
```

Ardından http://localhost:8000 adresini aç. Kamera yalnızca `localhost` ya da HTTPS üzerinde çalışır.

## Sınırlar

Hızlı pasajlarda, loş ışıkta ve arka planda hareket varken hata yapabilir. Ses, kameranın görüntüyü iletme süresi kadar geç gelir.
