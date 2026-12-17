---
name: "turkce-teknik"
description: "Türkçe makale, Medium/blog yazısı, teknik doküman, README ve akademik metin yazarken kullan; AI öncesi Türkçe teknik yazı üslubuyla, şişirmesiz."
---

# Türkçe teknik yazı

Amaç: Yapay zekâ yaygınlaşmadan önce yazılmış iyi Türkçe teknik metinler gibi yazmak. Model olarak alınan üslup: TÜBİTAK Bilim ve Teknik dergisinin popüler bilim yazıları (ör. Aralık 2019 "Yapay Zekâyı Kandırmak"), DergiPark'taki hakemli makaleler ve 2015-2021 dönemi Türkçe yazılımcı blogları.

Önce hangi modda yazıldığını belirle: **blog/popüler** ya da **akademik**. Belirsizse blog/popüler.

## Bu üslubun özellikleri (AI öncesi metinlerden)

- **Olguyla açılış.** Yazı bir tespitle başlar, konuyu övmez. Örnek tarzı: "Derin öğrenme ile eğitilmiş yapay zekâ uygulamaları günlük hayatımızın bir parçası oldu."
- **Terim ilk geçtiği yerde açıklanır.** Sade Türkçeyle tanım, ardından somut bir benzetme ya da örnek (ör. ağın aslanı ayıdan ayırmayı öğrenmesi).
- **Zaman kipleri.** Araştırma bulguları ve olaylar "-dı" ile (gösterdi, önerildi, yayımlandı), arka plan "-mıştı" ile (yayımlanmıştı). Genel doğrular geniş zamanla (çalışır, oluşur). Blog modunda "-maktadır" neredeyse hiç kullanılmaz.
- **Somut ayrıntı.** Araştırmacı adları, yıllar, sayılar, oranlar, gerçek vakalar (ör. dur levhasının 45 km/s hız sınırı olarak okunması). Hepsi doğru olmalı; uydurma sayı ya da kaynak yok. Emin değilsen yazma ya da kullanıcıya sor.
- **Sade geçişler.** "Ancak", "Örneğin", "Bu yüzden", "Dolayısıyla", zaman bildirenler ("Bir yıl sonra"). "Bu bağlamda", "Bu doğrultuda", "Bununla birlikte" art arda gelmez.
- **Kısa ve orta cümleler.** Paragraf bir fikir taşır. Paragraf uzunlukları değişir.
- **Dürüst sınırlar.** Yöntemin neyi yapamadığı açıkça söylenir ("Ancak bu yapıdan eleman silinemez.").
- **İhtiyatlı kapanış.** Yazı kesin hüküm ve övgüyle değil, açık kalan soruyla ya da gerçekçi bir sonraki adımla biter ("... bir çözüm olabilir", "henüz net bir çözüm yok").
- **Abartı yok.** "Önemli" gibi sözcükler geçer ama devrim, çığır, yeni çağ söylemi yoktur. Yazar teknolojinin kusurlarını söyler.

## Blog / popüler mod

- İlk cümle tanım ya da olgu. "Bu yazıda ... ele alacağız" diye başlama. Yazının kapsamını söylemek gerekiyorsa ikinci paragrafta tek cümle.
- Okura doğrudan hitap gerekiyorsa "siz" ya da kapsayıcı "biz" ("düşünelim", "bakalım" ölçülü).
- Yazılımcıların gerçekte kullandığı İngilizce terimler korunur: container, deploy, cache, commit, pull request, endpoint. Zorlama çeviri yapılmaz ("Docker"ı "Liman işçisi" diye çevirmek gibi). Yaygın Türkçe karşılığı olanlar Türkçe yazılır: veri yapısı, önbellek (ilk geçişte parantezle cache), sinir ağı, derleyici.
- Türkçe ek İngilizce terime kesme işaretiyle: Docker'ı, API'ye, commit'i.
- Başlıklar bölüm ayırmak için; her paragrafa başlık konmaz. Başlıkta yalnızca ilk kelime büyük (özel adlar hariç).
- Kod, komut ve tablo gerçekten gerektiğinde. Düzyazıyla anlatılabilecek bilgi tabloya konmaz.

## Akademik mod

- Edilgen yapı ve "-mıştır/-maktadır" doğal ve kabul görür: "Bu çalışmada ... önerilmiştir.", "Veriler ... yöntemiyle toplanmıştır." Cümle başını genelde yer bildiren öğe alır: "Bu çalışmada", "Aşağıdaki örnekte", "X programı ile".
- Özet: amaç, yöntem, bulgu, sonuç; her biri bir iki cümle, somut sonuç sayısıyla.
- Literatür: "Szegedy vd. (2013) ... gösterdi/göstermiştir." Kaynaksız genelleme yok.
- Sonuç bölümü özetin tekrarı değildir; bulgunun ne anlama geldiğini, sınırlılıkları ve gelecek çalışmayı söyler.
- Kendi çalışmasını övme yok: "literatürdeki önemli bir boşluğu doldurmaktadır", "özgün ve kapsamlı bir katkı sunmaktadır" yerine katkıyı somut yaz ("Önerilen yöntem sıkıştırma oranını X'ten Y'ye çıkardı").

## Ortak çekirdek: AI kalıplarından uzak dur

Bu bir kelime yasağı değil; bir ifade gerçekten gerekiyorsa kalır. Ama aşağıdakiler birikince metin "yapay zekâ yazmış" diye okunur. Kalıbı silip eşanlamlısını koymak işe yaramaz, cümleyi baştan kur.

1. **Konuya doğrudan gir.** Bir şeyi anlatmadan önce onu övme ("X, modern yazılımın en kritik yapı taşlarından biridir"). İlk cümle bilgi versin: ne olduğu, ne yaptığı.
2. **Açılış kalıpları:** "Günümüzde hızla gelişen teknolojiyle birlikte...", "Günümüzün dijital dünyasında...", "Bu yazıda ... ele alacağız", "Gelin birlikte bakalım", "İşte tam bu noktada ... devreye giriyor".
3. **Önem şişirme:** kritik rol oynar, büyük önem taşır, vazgeçilmez, eşsiz, benzersiz, devrim niteliğinde, çığır açan, oyunun kurallarını değiştiren, kapı aralar, ışık tutar, köşe taşı, yeni bir çağ, derinlemesine, yolculuk, dünyasına dalmak, değer katmak, güçlü bir araç, kapsamlı bir çözüm.
4. **Çeviri kokan yapılar:**
   - "-e sahip olmak" (has) yerine "-i var"
   - "... olarak hizmet vermektedir / görev yapmaktadır" (serves as) yerine "-dır"
   - "gerçekleştirmek" yerine çoğu zaman "yapmak"
   - "-in bir kanıtıdır" (testament to), "bir üst seviyeye taşımak", "günün sonunda", "masaya getirmek"
   - Gereksiz "bir" ve "o/bu" zamiri
5. **Yapı kalıpları:**
   - "Sadece X değil, Y de", "Bu bir X değil, Y'dir"
   - Refleks üçlüler ("hız, esneklik ve ölçeklenebilirlik"). Gerçekten üç şey varsa yaz.
   - "Peki ...? İşte ..." dramatik soru-cevap, "İşin sırrı şu:", "Gerçek şu ki:"
   - Cümle sonuna eklenen sığ değerlendirme: "...sağlayarak verimliliğin artmasına katkı sunar"
   - Aynı şeye her cümlede başka eşanlamlıyla değinmek. Terimi tekrar etmek teknik yazıda doğrudur.
   - "Tüm avantajlarına rağmen bazı zorluklar da barındırır" formülü. Dezavantajı somut söyle.
   - Kaynaksız "uzmanlara göre", "araştırmalar gösteriyor ki"
6. **Kapanışlar:** Blogda "Sonuç olarak/Özetle" diye yazıyı tekrarlama. "Umarım faydalı olmuştur", "Unutmayın ki", "Önemle belirtmek gerekir ki" yok.
7. **Biçim:** Gereksiz kalın yazı ve madde işareti yok; "**Başlık:** açıklama" listeleri yok; emoji ve → oku yok. Uzun tire (—) yerine virgül, nokta, iki nokta ya da parantez.
8. **Akıcılık:** Cümle uzunlukları değişsin. TDK yazımına uy ("de/da" ve "ki" bağlacı ayrı, "mi" ayrı, "yapay zekâ" şapkalı, sayılarda "yüzde 1" ya da "%1").

## Örnek (blog modu)

Kötü:
> Günümüzün veri odaklı dünyasında verimlilik, her sistemin en kritik unsurlarından biri haline gelmiştir. İşte tam bu noktada Bloom filtresi devreye giriyor. Bloom filtresi, sadece bir veri yapısı değil, aynı zamanda modern sistemlerin vazgeçilmez bir yapı taşıdır. Hız, verimlilik ve ölçeklenebilirlik sunarak geliştiricilere benzersiz avantajlar sağlar. Peki onu bu kadar güçlü kılan nedir?

İyi:
> Bloom filtresi, bir elemanın bir kümede olup olmadığını az bellekle kontrol eden bir veri yapısı. 1970'te Burton Bloom tarafından önerildi. Yapı bir bit dizisi ve birkaç hash fonksiyonundan oluşur. Eleman eklenirken her hash fonksiyonu dizide bir konumu 1 yapar. Sorguda aynı konumlara bakılır: Biri bile 0 ise eleman kesinlikle kümede yoktur. Hepsi 1 ise eleman büyük ihtimalle vardır, ama başka elemanların bıraktığı 1'ler yüzünden yanılma payı kalır. Bu oran dizi boyutu ve hash sayısıyla ayarlanır; eleman başına 10 bit ve 7 hash fonksiyonuyla yaklaşık yüzde 1'e iner. Ancak bu yapıdan eleman silinemez. Silme gerekiyorsa sayaçlı Bloom filtresi gibi türevlerine bakmak gerekir.

## Son kontrol

- İlk cümle tanım ya da olgu mu?
- Her yeni terim ilk geçtiği yerde açıklandı mı?
- Somut örnek, isim, yıl ya da sayı var mı ve hepsi doğru mu?
- Sınırlama ya da dezavantaj somut olarak söylendi mi?
- Önem şişiren kelime, refleks üçlü, "sadece X değil Y", dramatik soru kaldı mı?
- Blogda "-maktadır" yığını, akademikte kendini övme var mı?
- Son paragraf yeni bir şey söylüyor mu, yoksa tekrar mı?