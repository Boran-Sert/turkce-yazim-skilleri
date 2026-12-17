# Türkçe yazım skilleri

Claude için üç Türkçe yazım skill'i. Amaçları, Claude'un Türkçe metinlerinde sık görülen yapay zekâ kalıplarını (önem şişirme, "sadece X değil, Y de" yapısı, İngilizceden kopya ifadeler, gereksiz biçimlendirme) azaltmak ve metni bağlamına uygun bir üslupla yazdırmak.

| Skill | Ne zaman | Üslup |
|---|---|---|
| `turkce-gundelik` | Sohbet cevapları | "Siz" hitabıyla, resmi ama gündelik |
| `turkce-resmi` | E-posta, dilekçe, iş yazışması | Kısa, net, doğru hitap ve kapanış |
| `turkce-teknik` | Makale, blog, README, akademik metin | AI öncesi Türkçe teknik yazı |

Üç skill'de de aynı "ortak çekirdek" bölümü var. Bu bölüm kaçınılacak kalıpları listeler. Kalan kısımlar her skill'in kendi alanına özeldir.

## Kurulum

**Claude Code:** Kullanmak istediğiniz klasörü kişisel skill klasörünüze kopyalayın.

```bash
git clone https://github.com/<kullanici-adi>/turkce-yazim-skilleri.git
cp -r turkce-yazim-skilleri/skills/* ~/.claude/skills/
```

**Claude uygulaması:** Her skill klasörünü (`SKILL.md` içinde olacak şekilde) zip'leyip uygulamanın skill yükleme ekranından ekleyin.

## Nasıl hazırlandı

Kaçınılacak kalıplar, Wikipedia'daki WikiProject AI Cleanup ekibinin "Signs of AI writing" rehberinden alınıp Türkçeye uyarlandı. Rehberin vurguladığı bir nokta skill'lere de yansıdı: Uzun tire gibi yüzeysel işaretler zamanla kayboluyor, ama önemi şişirme ve refleks üçlüler gibi alışkanlıklar kalıyor. Bu yüzden skill'ler kelime yasağı gibi değil, cümleyi baştan kurmaya yönelik yazıldı.

Alanlara özel kısımlar için şu kaynaklara bakıldı:

- **Gündelik:** Türkçe Ulusal Derlem'e dayanan sıklık sözlüğündeki en sık kelimeler (temel fiiller: ol, et, yap, al, gel, ver) ve söylem belirleyicileri üzerine yapılan derlem çalışmaları (yani, işte, şey, aslında, tamam).
- **Resmi:** Kurumsal e-posta yazım kılavuzları. Özellikle kapanışın otomatik değil içeriğe ve alıcıya göre seçilmesi kuralı.
- **Teknik:** TÜBİTAK Bilim ve Teknik dergisinin Aralık 2019 sayısındaki "Yapay Zekâyı Kandırmak" yazısı, DergiPark'taki Türkçe akademik söylem çalışmaları ve 2015-2021 döneminin Türkçe yazılımcı blogları.

## Sınırlar

Bu skill'ler bir metni yapay zekâ tespit araçlarından gizlemek için değil, okunur ve doğal Türkçe yazmak için hazırlandı. Kalıplardan kaçınmak metnin doğru olduğunu garanti etmez; içerik ayrıca kontrol edilmeli. Skill'ler şimdilik yalnızca Türkçe metinler için. İngilizce metinlere uygulanmaz.

## Kaynaklar

- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
- [Pangram: Yapay zekâ ile yazılmış metinlerin 9 belirtisi](https://www.pangram.com/tr/signs-of-ai-writing)
- [Bilim ve Teknik, Aralık 2019: Yapay Zekâyı Kandırmak](https://bilimteknik.tubitak.gov.tr/system/files/makale/28_36_yapay_zeka.pdf)
- [Bezmialem Vakıf Üniversitesi: Kurumsal Mail Yazma Kuralları](https://btegitim.bezmialem.edu.tr/docx/KurumsalMailYazmaKurallari.pdf)
- Aksan, Y. vd. (2017). *A Frequency Dictionary of Turkish*. Routledge.

## Lisans

MIT. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakın.
