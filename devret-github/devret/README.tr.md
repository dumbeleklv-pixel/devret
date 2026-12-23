![/devret bütün sohbeti tek bir metin dosyasına çevirir](images/cover-tr.png)

# devret

Projenin ortasında kredim bitip duruyordu. Başka yapay zekaya geçiyordum, hiçbir şeyden haberi yok. Ne yaptık, neyi beğenmedim, nerede kaldık, hepsini baştan anlatıyordum.

Artık kredi bitmeden tek komut yazıyorum: `/devret`. Claude bütün sohbeti tarıyor ve uzun bir `.txt` çıkarıyor. Onu öbür yapay zekaya atıyorum, kaldığı yerden devam ediyor.

![Aynı istek, dosya olmadan ve dosyayla](images/before-after-tr.png)

## Kurulum

**Claude uygulaması:** Projeyi indir, `devret` klasörünü zip yap, skill olarak ekle.

**Claude Code:** `devret` klasörünü `~/.claude/skills/` içine at ya da şunu yaz:

```
/plugin marketplace add YOUR-NAME/devret
/plugin install devret@devret
```

## Kullanım

1. Biraz kredin varken `/devret` yaz.
2. Çıkan `.txt` dosyasını öbür yapay zekaya at, "bunu oku, kaldığımız yerden devam et" yaz.

ChatGPT, Gemini, Codex, Cursor, metin okuyan hepsinde olur.

## İçine ne yazıyor

- nerede kaldığın ve sırada ne olduğu
- koyduğun kurallar ve daha önce "olmaz" dediklerin
- ne yapıldı, nasıl yapıldı, hangi dosyada
- çıkan hatalar ve nasıl çözüldükleri

Dosyanın neye benzediğini görmek için: [ornek.txt](ornek.txt)

## Sorulabilecekler

**Kredi yiyor mu?** Uzun metin yazmak biraz yer. Onun dışında dosya açmaz, arama yapmaz, soru sormaz. Önemli yarıyı önce yazar, ortada biterse o kısım elinde kalır.

**Kredim çoktan bittiyse?** O sohbet için geç. Biraz erken yaz.

**Yeni yapay zeka birebir aynı mı olur?** Hayır. Öncekinin bildiğini bilir ama kendi bildiği gibi çalışır.

**Şifreler?** Yazmaması gerekiyor. Yine de göndermeden önce dosyaya bak.

Yeni yapay zeka bir şeyi yine yanlış anladıysa issue aç, neyi kaçırdığını yaz.

[English](README.md)
