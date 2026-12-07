# Antigravity’de Gemini 4 Neon: Nasıl Kullanılır, Neden Bu Kadar Sevildi?

Umut Cihan Pehlivan · 7 Aralık 2026 · 4 dk okuma  
Kaynak: https://ucpehlivan.web.app/yazi/antigravity-neon/

![Koyu lacivert zeminde solda “Araç testi” etiketi ve büyük harflerle “Antigravity’de Neon dönemi” yazısı; “Neon” kelimesi mavi. Sağda elinde kahve bardağı tutan bıyıklı maskot, eliyle yazıyı gösteriyor.](https://ucpehlivan.web.app/yazi/antigravity-neon/kapak.webp)

**Özet:** Gemini 4 Neon, Antigravity’de derin Carbon ile hızlı Hydrogen arasında duran model. Ücretli planlarda yeni sohbetlerin varsayılanı. Sevilmesinin üç sebebi var: Carbon kadar güçlü sonuç, daha düşük görev maliyeti ve Hydrogen ile ekip olarak çalışabilmesi (Orchestrator). Pratik kural: Günlük işte Orchestrator (Neon + Hydrogen), her adımı derin düşünmek gereken işte tek başına Neon, küçük işte Hydrogen.

Google Antigravity, yapay zeka ajanlarıyla kod yazmak için kurulmuş bir çalışma ortamı. Uygulama, komut satırı (CLI) ve editör eklentisi olarak çalışıyor. İşi sen tarif ediyorsun, ajan planlıyor, kodu yazıyor ve test ediyor.

18 Kasım 2026’da Antigravity’ye yeni bir model geldi: **Gemini 4 Neon**. Birkaç gün içinde ücretli planlarda yeni sohbetlerin varsayılan modeli oldu. Geliştirici forumlarında ve sosyal medyada da en çok konuşulan model hâline geldi.

Bu yazıda üç soruya cevap var: Neon nerede duruyor, neden bu kadar sevildi ve Antigravity’de nasıl kullanılır?

## Neon, model ailesinin neresinde duruyor?

Gemini 4 modellerinin adları kimya elementlerinden geliyor. Adlar sırayı anlatmıyor, o yüzden ilk bakışta kafa karıştırıyor. Google’ın kendi tarifi şu: **Carbon** en derin ve uzun işler için, **Hydrogen** hızlı günlük işler için. **Neon** ikisinin ortasında: zorlu ama günlük kodlama işleri için.

Aşağıdaki tablo, Antigravity’deki seçenekleri iş türüne ve plana göre özetliyor.

Neon’un bağlam penceresi Antigravity’de 512 bin token’a kadar çıkıyor. Bu, orta büyüklükte bir projenin önemli dosyalarını aynı anda görebilmesi demek.

## Neden bu kadar sevildi? Üç sebep

**1. Daha ucuz, ama daha zayıf değil.** Google’a göre Neon, varsayılan High seviyesinde Carbon’dan görev başına yaklaşık %32 daha ucuz çalışıyor. Bağımsız ölçüm sitesi Artificial Analysis’in genel zeka endeksinde ise Neon 61 puanla Carbon’un (60) önünde. Ajanla kodlama endeksinde de ilk sırada.

Normalde daha ucuz model, daha zayıf model demek. Neon’da bu denge ilk kez geliştiricinin lehine döndü. Sevilmesinin ana sebebi bu.

**2. Tek başına değil, ekip olarak çalışıyor.** Neon, Orchestrator modunda planlayıcı oluyor. Planı ve zor kararları Neon veriyor, rutin işleri hızlı ve ucuz Hydrogen yapıyor. Sonraki bölümde bunu ayrıntılı anlattım.

**3. Seçmek için ayar gerekmiyor.** Planın Neon’u içeriyorsa yeni sohbetler zaten Neon ile başlıyor. Hiçbir şeyi değiştirmeden en dengeli modelle çalışıyorsun. Bir aracın yaygınlaşmasında bu küçük detay sanıldığından büyük rol oynuyor.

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

Neon’u bu kadar popüler yapan şey tek bir benchmark değil. Güçlü, ucuz ve varsayılan olması bir araya geldi. En iyi sonucu da en büyük modeli seçmek değil, işe uygun ekibi kurmak veriyor.
