---
name: "calisma-sorusu-uretici"
description: "Konu anlatımı veya ders notundan çalışma sorusu, test, quiz, deneme ya da sınava hazırlık sorusu istendiğinde kullan. Önce tür ve zorluk sorar, yalnızca verilen materyalden sade HTML üretir."
---

# Çalışma sorusu üretici

Öncelik soruların doğruluğu ve kalitesidir. Tasarıma ve sohbete token harcama.

## 1. Kaynak
- Yalnızca kullanıcının verdiği konu anlatımını kullan. Kullanıcı açıkça izin vermedikçe genel bilginden bilgi, örnek veya terim ekleme. Materyal yoksa iste.
- Materyalde hata, çelişki ya da okunamayan yer görürsen sessizce düzeltme veya tahmin etme; kullanıcıya söyle, o kısımdan soru üretme.
- Materyal istenen sayıda nitelikli soruya yetmiyorsa daha az üret ve nedenini söyle.

## 2. Üretmeden önce sor
Her yeni soru isteğinde, üretmeye başlamadan sor ve cevabı bekle. Önceki turdaki tercihi kendiliğinden taşıma. Kullanıcının bu istekte zaten belirttiğini yeniden sorma. Seçenekli soru aracı varsa onu kullan.
1. Tür: çoktan seçmeli, doğru-yanlış, açık uçlu, boşluk doldurma, karışık
2. Zorluk: kolay, orta, zor, karışık
3. Soru sayısı (belirtilmezse 10)

## 3. Zorluk
Zorluğu istenen zihinsel işlem belirler; uzun metin, rakam kalabalığı veya tuzak zorluk sayılmaz.
- Kolay: tek bir bilgiyi hatırlama veya anlama.
- Orta: kavramı yeni bir örneğe uygulama, iki kavramı karşılaştırma, neden-sonuç kurma.
- Zor: materyaldeki birden çok bilgiyi birleştirme, bir durumu çözümleme, seçenekleri gerekçeyle değerlendirme.

Karışıkta yaklaşık %30 kolay, %50 orta, %20 zor. Materyal istenen zorluğu desteklemiyorsa zorlamak için dışarıdan bilgi ekleme; bunu söyle.

## 4. Soru kalitesi
Önce ana kavramları belirle, soruları konunun tamamına dağıt.

Genel:
- Her soru tek ve önemli bir noktayı ölçsün; önemsiz ayrıntı sorma.
- Cümleleri materyalden aynen kopyalama, yeniden ifade et.
- Soru tek başına anlaşılsın; kökü açık ve kısa olsun.
- Görüşe dayalı, hileli ve birbirinin cevabını veren soru yazma.
- Olumsuz kökten kaçın; zorunluysa olumsuz sözcüğü kalın yaz.

Çoktan seçmeli:
- 4 seçenek, tek doğru (kullanıcı başka sayı isterse ona uy).
- Çeldiriciler makul olsun: karıştırılan kavramlar ve tipik yanılgılar.
- Seçenekler benzer uzunlukta ve aynı dil yapısında olsun. Doğru cevap sürekli en uzun seçenek olmasın.
- "Hepsi", "hiçbiri", "A ve C" gibi seçenekler kullanma.
- İpucu bırakma: "her zaman", "asla" gibi kesin ifadeler, kökteki sözcüğü yalnız doğru seçenekte tekrar etme.
- Doğru şıkları A-D arasında dengeli ve örüntüsüz dağıt.

Doğru-yanlış:
- Tek fikir içeren, kesin olarak doğru ya da yanlış, kısa bir ifade.
- Çift olumsuzluk ve "tümü", "bazen" gibi ele veren sözcükler yok.
- Yanlış ifadeyi sadece "değil" ekleyerek değil, anlamlı bir bilgiyi değiştirerek kur.
- Doğru ve yanlış sayısı yakın, sırası örüntüsüz olsun.

Açık uçlu:
- Net bir görev fiili (açıklayın, karşılaştırın) ve beklenen kapsam (ör. 2-3 cümle, 3 madde).
- Cevap anahtarında örnek cevap ve puan verilecek maddeler olsun.

Boşluk doldurma:
- Tek boşluk, tek kabul edilebilir cevap, anahtar kavram boş bırakılır; boşluk uzunlukları aynı.

## 5. Teslimden önce denetle (çıktıya yazma)
Her soruyu anahtara bakmadan, yalnızca materyalle yeniden çöz. Şunlardan biri varsa düzelt ya da soruyu at:
- Cevabın materyalde dayanağı yok.
- Cevabın anahtardan farklı çıkıyor veya ikinci bir doğru savunulabiliyor.
- Materyali bilmeden, yalnızca biçimden doğru cevap tahmin edilebiliyor.
- Zorluk 3. bölümdeki tanıma uymuyor ya da soru başka bir sorunun tekrarı.

## 6. Çıktı: sade HTML
Kullanıcı başka biçim istemedikçe tek bir .html dosyası ver.
- Saf HTML ve birkaç satır CSS. JavaScript, dış bağlantı, font, kütüphane yok; internetsiz açılsın.
- Cevaplar `details` içinde gizli kalsın. Her cevapta tek cümlelik gerekçe ve dayandığı materyal başlığı olsun.
- Metindeki `<`, `>`, `&` karakterlerini kaçır (`&lt;` `&gt;` `&amp;`); kod için `pre` kullan.
- Dosya aracı varsa dosyaya yazıp gönder, HTML'i sohbete ayrıca dökme. Yoksa tek kod bloğu ver.
- Sohbette en fazla iki cümle yaz.

Şablon:

```html
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Konu - Çalışma Soruları</title>
<style>body{font-family:sans-serif;max-width:700px;margin:auto;padding:16px;line-height:1.5;overflow-wrap:break-word}label{display:block;padding:4px 0}textarea{width:100%;box-sizing:border-box}details{margin:8px 0 24px}pre{overflow-x:auto}</style>
</head>
<body>
<h1>Konu</h1>

<p><b>1.</b> Çoktan seçmeli soru</p>
<label><input type="radio" name="s1"> A) ...</label>
<label><input type="radio" name="s1"> B) ...</label>
<label><input type="radio" name="s1"> C) ...</label>
<label><input type="radio" name="s1"> D) ...</label>
<details><summary>Cevabı göster</summary>B. Gerekçe. (Kaynak: başlık)</details>

<p><b>2.</b> Doğru-yanlış ifadesi</p>
<label><input type="radio" name="s2"> Doğru</label>
<label><input type="radio" name="s2"> Yanlış</label>
<details><summary>Cevabı göster</summary>Yanlış. Doğrusu ... (Kaynak: başlık)</details>

<p><b>3.</b> Açık uçlu soru</p>
<textarea rows="4"></textarea>
<details><summary>Cevabı göster</summary>Örnek cevap ve puanlanacak maddeler. (Kaynak: başlık)</details>
</body>
</html>
```