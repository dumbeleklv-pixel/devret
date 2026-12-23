---
name: devret
description: Bütün sohbeti tarayıp başka bir yapay zekanın kaldığı yerden devam edebileceği uzun, ayrıntılı bir devir metni (.txt) yazar. "/devret", "kredim bitiyor", "başka yapay zekaya geçeceğim", "ChatGPT'ye anlat" deyince kullan.
---

# Devret

Kullanıcı bu işe başka bir yapay zekayla (ChatGPT, Gemini, Codex, Cursor...) devam edecek. O yapay zeka bu sohbeti görmedi. Bildiğin her şeyi ona aktaran tek bir `.txt` dosyası yaz.

Ölçü: kullanıcı yeni yapay zekaya hiçbir şeyi ikinci kez anlatmak zorunda kalmamalı.

## Krediyi koru

Kredi bitmek üzere olabilir. Metin uzun olacak, onun dışında hiçbir şeye kredi harcama.

- Sohbet zaten önünde. Dosya okuma, arama yapma, komut çalıştırma, alt ajan açma.
- Soru sorma, plan anlatma, taslak yazma. Doğrudan dosyayı yaz.
- Metni sohbete de yapıştırma. Yalnızca dosyada olsun.
- Bir değerden emin değilsen dosyaya bakmak yerine yanına "(kontrol et)" yaz. Asla uydurma.
- Dosyayı iki parçada yaz: önce 1-5. bölümler, sonra aynı dosyanın sonuna 6-12. bölümler. Kredi yarıda biterse en önemli kısım kaydedilmiş olur.

Dosya yazma aracın yoksa metni sohbette tek bir kod bloğu olarak ver.

## Sohbeti nasıl tara

İlk mesajdan son mesaja kadar sırayla git. Yalnızca sonunu özetleme. Üstte önceki konuşmanın özeti varsa onu da kat. Şunları yakala:

- kullanıcının her isteği, kuralı, "beğendim" ve "olmamış" dediği her şey
- yapılan her iş: ne, nasıl, hangi dosyada, neden öyle
- denenip vazgeçilenler ve sebebi
- çıkan hatalar ve nasıl çözüldükleri
- kesin değerler: renk, süre, ölçü, fiyat, isim, yazı, adres, komut

## Dosya

Adı `devir-<proje-adi>.txt`. Kullanıcının dilinde yaz. Düz metin olsun: başlıklar büyük harfle ve numaralı, maddeler `-` ile. Yıldız, diyez, tablo kullanma. Boş kalan bölümü atla.

1. SANA TALİMAT. Yeni yapay zekaya doğrudan seslen: Hepsini oku. Kurallar bağlayıcı. Çalışanı bozma, sıfırdan yazma. Görmediğin dosyayı tahmin etme, iste. Başlamadan önce projeyi, kalınan yeri, sıradaki işi ve en önemli 5 kuralı kendi cümlelerinle yaz, kullanıcı onaylayınca başla.
2. PROJE NE. Ne işe yarıyor, kim için, bitince nasıl olacak, nerede duruyor.
3. TAM KALDIĞIMIZ YER. Kullanıcının son isteği kendi sözüyle. Biten, yarım kalan, denenmemiş olan.
4. BUNDAN SONRA NE YAPILACAK. Sırayla, hemen başlanacak kadar açık. Her adım için ne, nerede, nasıl, bitince nasıl görünmeli. Kullanıcının istediğiyle senin önerini ayır.
5. KURALLAR VE ZEVK. Kullanıcının koyduğu her kural, mümkünse kendi cümlesiyle. Sevdikleri. Sevmedikleri ve bir daha önerilmeyecekler, sebebiyle. Nasıl konuşulmasını istediği.
6. BAŞTAN SONA NE YAPTIK. Sırayla anlat: ne istendi, ne yapıldı, nasıl yapıldı, kullanıcı ne dedi, ne değişti.
7. PROJENİN ŞU ANKİ HALİ. Parça parça her ekran, bölüm veya özellik: nasıl görünüyor, nasıl davranıyor, hangi dosyada, kesin değerleri.
8. DOSYALAR. Önemli dosyalar, ne yaptıkları, neyin neye bağlı olduğu, dokunulmayacaklar, kullanılmayanlar.
9. NASIL ÇALIŞTIRILIR VE DENENİR.
10. KARARLAR. Neyi seçtik, neyi eledik, neden.
11. HATALAR VE ÇÖZÜMLERİ. Aynı hataya düşmesin.
12. YÜKLENECEK DOSYALAR. Yeni yapay zeka klasörü göremiyorsa kullanıcının vermesi gerekenler.

## Uzunluk ve anlatım

- Uzun yaz. Kısa cevap isteyen tercihler bu dosya için geçerli değil. Kısa sohbette yaklaşık 800, orta boy projede 2000-3000, büyük projede 4000-6000 kelime.
- Uzunluk ayrıntıdan gelsin, tekrardan değil. Bir bilgiyi tek yerde yaz.
- Tarif et. "Modern bir giriş var" yerine "giriş 6 saniye sürüyor, siyah ekranda logo beliriyor, sonra ana sayfa açılıyor" yaz.
- Okuyan hiçbir şey bilmiyor. "Yukarıda konuştuğumuz gibi" yazma, sohbette takılan isimleri açıkla.
- Fikir değiştiyse son hali geçerlidir. Eskisini "denendi, beğenilmedi" diye yaz.
- Çalıştığı görülen, denenmemiş ve bozuk olanı açıkça ayır.
- Şifre, token, API anahtarı ve özel hayat bilgisi yazma. Yalnızca nerede durduğunu söyle: "bot token'ı .env dosyasında".

## Teslim

Dosyayı ver ve yalnızca şunu söyle: "Yeni yapay zekaya bu dosyayı yükle ve 'bunu oku, kaldığımız yerden devam et' yaz." Yüklenecek başka dosya varsa adlarını ekle.

## İkinci kez istenirse

Bu sohbette devir dosyası zaten yazıldıysa baştan yazma. Yalnızca değişen satırları düzelt, 3 ve 4. bölümü yenile.
