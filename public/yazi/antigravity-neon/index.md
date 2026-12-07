# Antigravity’de Gemini 4 Neon: Nasıl Kullanılır, Neden Bu Kadar Sevildi?

Umut Cihan Pehlivan · 7 Aralık 2026 · 5 dk okuma  
Kaynak: https://ucpehlivan.web.app/yazi/antigravity-neon/

![Koyu lacivert zeminde üstte büyük harflerle “Antigravity + Neon” yazısı; “Neon” kelimesi mavi. Turuncu gömlekli bıyıklı maskot, elindeki koyu kare simgeyi öne doğru gösteriyor; simgede renk geçişli bir A harfi var.](https://ucpehlivan.web.app/yazi/antigravity-neon/kapak-2.webp)

**Özet:** Kodlama ajanlarında uzun süre geride görünen Google, Gemini 4 Neon ile atak yaptı. Neon, Antigravity’de ücretli planların varsayılan modeli. Neon, Claude Opus 5.5 seviyesinde: Artificial Analysis zeka endeksinde 62’ye 59 önde, görev başına maliyeti ise yaklaşık üçte bir daha düşük. Asıl çekici yanı paket: Google AI Pro üyeliğiyle Neon; Antigravity, Gemini uygulaması, 5 TB depolama ve Gemini Notebook gibi birçok ürünle birlikte geliyor.

Kodlama ajanları dendiğinde uzun süre akla ilk gelen isimler Claude ve GPT oldu. Google’ın modelleri güçlüydü ama bu alanda bir adım geride görünüyordu.

18 Kasım 2026’da bu tablo değişti. Google, kendi ajan tabanlı geliştirme ortamı **Antigravity**’ye **Gemini 4 Neon**’u ekledi. Birkaç gün içinde Neon ücretli planlarda yeni sohbetlerin varsayılan modeli oldu. Geliştirici forumlarında ve sosyal medyada da en çok konuşulan model hâline geldi.

Antigravity, yapay zeka ajanlarıyla kod yazmak için kurulmuş bir çalışma ortamı. Uygulama, komut satırı (CLI) ve editör eklentisi olarak çalışıyor. İşi sen tarif ediyorsun, ajan planlıyor, kodu yazıyor ve test ediyor.

Bu yazıda üç soruya cevap var: Google nasıl atak yaptı, Neon neden bu kadar sevildi ve Antigravity’de nasıl kullanılır?

## Neon, model ailesinin neresinde duruyor?

Gemini 4 modellerinin adları kimya elementlerinden geliyor. Adlar sırayı anlatmıyor, o yüzden ilk bakışta kafa karıştırıyor. Google’ın kendi tarifi şu: **Carbon** en derin ve uzun işler için, **Hydrogen** hızlı günlük işler için. **Neon** ikisinin ortasında: zorlu ama günlük kodlama işleri için.

Aşağıdaki tablo, Antigravity’deki seçenekleri iş türüne ve plana göre özetliyor.

Neon’un bağlam penceresi Antigravity’de 512 bin token’a kadar çıkıyor. Bu, orta büyüklükte bir projenin önemli dosyalarını aynı anda görebilmesi demek.

## Google’ın atağı: Neon neden bu kadar sevildi?

**1. Opus 5.5 seviyesinde bir model.** Neon’u gündeme taşıyan ilk şey sonuçları oldu. Bağımsız ölçüm sitesi Artificial Analysis’in zeka endeksinde Neon, en yüksek düşünme seviyesinde **62** puan alıyor. Claude Opus 5.5 ise en yüksek seviyesinde **59**’da kalıyor.

Aynı düşünme seviyesinde karşılaştırınca fark daha da açılıyor. Aşağıdaki tabloda iki modeli yan yana görebilirsin.

Google’ın kendi modelleri arasında da durum benzer. Google’a göre Neon, varsayılan High seviyesinde Carbon’dan görev başına yaklaşık %32 daha ucuz çalışıyor.

**2. Pro üyeliğiyle bir paket olarak geliyor.** Neon’u bu kadar yaygınlaştıran asıl şey bu. Neon için ayrı bir kodlama aboneliği gerekmiyor. Google AI Pro üyeliği Neon’u birçok başka ürünle birlikte veriyor:

Bu yüzden Neon’a geçiş çoğu kişi için yeni bir karar değildi. Zaten ödedikleri üyeliğin içinde, Opus 5.5 seviyesinde bir kodlama modeli bir gün kendiliğinden belirdi.

**3. Tek başına değil, ekip olarak çalışıyor.** Neon, Orchestrator modunda planlayıcı oluyor. Planı ve zor kararları Neon veriyor, rutin işleri hızlı ve ucuz Hydrogen yapıyor. Sonraki bölümde bunu ayrıntılı anlattım.

Üstüne bir de kolaylık var: Planın Neon’u içeriyorsa yeni sohbetler zaten Neon ile başlıyor. Hiçbir ayar değiştirmeden en dengeli modelle çalışıyorsun.

Kaynak: [Artificial Analysis · Gemini 4 Neon](https://artificialanalysis.ai/models/gemini-4-neon), [Neon ve Opus 5.5 karşılaştırması](https://artificialanalysis.ai/models/comparisons/gemini-4-neon-vs-claude-opus-5-5) (zeka endeksi v5.0.2) ve [Google AI planları](https://one.google.com/about/google-ai-plans/).

## Orchestrator: Neon planlıyor, Hydrogen uyguluyor

Orchestrator, iki modeli tek oturumda birleştiriyor. Her mesaj, salt okunur bir planlama adımıyla başlıyor. Neon planı ve mimariyi kuruyor. Hydrogen dosya düzenleme, paket güncelleme ve test çalıştırma gibi rutin adımları yapıyor.

Hydrogen bir yerde takılırsa iş Neon’a geri dönüyor. Örneğin bir doğrulama adımı iki kez başarısız olursa planı Neon yeniden kuruyor.

Google’ın önerisi de bu yönde: Çoğu özellik geliştirme işinde Orchestrator, her adımın en derin düşünmeyi gerektirdiği işte tek başına Neon, küçük işlerde tek başına Hydrogen.

## Adım adım: Antigravity’de Neon ile çalışmak

**1. Planını kontrol et.** Neon; ücretli Google AI Pro, Google AI Ultra ve Gemini Enterprise planlarında var. Ücretsiz ve Google AI Plus planlarında yok. Hydrogen ise ücretsiz plan dahil her planda var.

**2. Modeli seç.** Sohbet kutusunun altındaki model seçiciyi aç. Listeden Gemini 4 Neon’u seç. Planın Neon’u içeriyorsa model listenin en üstünde durur. Seçim sohbet boyunca kalır. Bir cevap sürerken modeli değiştirirsen ajan o cevabı eski modelle bitirir.

**3. Düşünme seviyesini ayarla.** Seçenekler Low, Medium, High ve Extra. Varsayılan Medium. Çoğu iş için yeterli. High’ı zor bir hata veya mimari karar için aç. Extra’yı yalnız gerçekten zor, tek seferlik bir problemde dene. Daha derin seviye daha uzun sürer ve daha çok kota harcar. Ayrıntısı [Max modu yazısında](https://ucpehlivan.web.app/yazi/max-modu/).

**4. Orchestrator’ı kur.** Model listesinde Orchestrator’a tıkla. Varsayılan ekip zaten Neon + Hydrogen. Kalıcı ayar için Settings › Models › Orchestrator Settings yolunu izle. Not: Gemini Enterprise’da ekip sabit; planlayıcı Carbon oluyor.

**5. Komut satırında kullan.** CLI’da hesabının açtığı modelleri “/model” komutu listeler. Neon’u doğrudan başlatmak için “agy --model gemini-4-neon” yazabilirsin. Düşünme seviyesini “/effort” ile değiştirirsin.

Kaynak: [Antigravity blogu](https://antigravity.google/blog/gemini-4-neon-in-google-antigravity/) (18 Kasım 2026) ve [Antigravity model dokümanı](https://antigravity.google/docs/models/).

Hangi modla başlayacağına karar vermek için üç soru:

1. İş birden çok dosyaya veya birden çok adıma mı yayılıyor?
2. Plan veya mimari kararı gerektiriyor mu?
3. Her adımda derin düşünme gerekiyor mu?

İlk ikisine “evet” diyorsan Orchestrator ile başla. Üçüne de “evet” diyorsan tek başına Neon kullan. Hiçbirine “evet” demiyorsan Hydrogen yeterli.

---

Google bu alanda bir süre geride kaldı ama Neon ile güçlü bir atak yaptı: Opus 5.5 seviyesinde bir model, daha düşük maliyet ve zaten kullandığın bir üyeliğin içinde. Neon’u bu kadar popüler yapan da bu üçünün bir araya gelmesi. En iyi sonucu ise en büyük modeli seçmek değil, işe uygun ekibi kurmak veriyor.
