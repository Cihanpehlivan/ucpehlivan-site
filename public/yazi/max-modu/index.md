# Yapay Zekada “Max” Modunu Açmayı Bırak

Umut Cihan Pehlivan · 30 Kasım 2026 · 4 dk okuma  
Kaynak: https://ucpehlivan.web.app/yazi/max-modu/

![Koyu zeminde solda büyük harflerle “Araç testi: Max modunu açmayı bırak” yazısı. Sağda elinde kahve bardağı tutan bıyıklı maskot, üzerinde kırmızı çarpılı “MAX” yazan bir anahtarı parmağıyla kapatıyor.](https://ucpehlivan.web.app/yazi/max-modu/kapak.webp)

**Özet:** En üst düşünme modu (Max / XHigh), bir alt moda göre 1.7 ile 6.1 kat daha pahalı. Yedi modelde, en üst modda skorun düştüğü testlerin oranı %6 ile %22 arasında. Günlük işte Medium veya High yeterli. Max’i yalnız gerçekten zor, tek seferlik bir problemde açıyorum.

Çoğu yapay zeka aracında bir düşünme ayarı var: Low, Medium, High, bazılarında XHigh ve Max. Ayar yükseldikçe model, cevap vermeden önce daha uzun düşünüyor.

Uzun süre en üst modu açık tuttum. Mantığım basitti: Daha çok düşünen model, daha iyi cevap verir. Claude’da da öyle yaptım: E-posta taslağından kod düzeltmeye kadar hemen her işte Max açıktı.

Yeni bir test verisi bu varsayımı bozdu. En üst modda model daha pahalı çalışıyor. Birçok testte de daha düşük skor alıyor.

## Veriler ne diyor?

Yedi model, farklı düşünme modlarında onlarca testte ölçüldü. Aşağıdaki tablo şunu sayıyor: En üst moda geçince skorun en az 1.5 puan düştüğü testler.

Dikkat: Bu rakam puanın ne kadar düştüğü değil. Skorun düştüğü testlerin oranı. Claude Fable 5.2’de 45 testin 10’unda skor düştü.

Bu düşüş için ödenen fark da küçük değil. Claude Sonnet 5.5’te High’dan Max’e geçmek görev başı maliyeti 2.5¢’ten 15¢’e çıkarıyor: 6.1 kat.

Kaynak: [Artificial Analysis](https://artificialanalysis.ai) ve Priors ölçümleri (25 Kasım 2026). Derleyen: @AdamHolterer.

## Daha pahalı, daha düşük: Dört örnek

Oranlar genel tabloyu veriyor. Tek bir testteki eğriye bakınca durum daha net görünüyor. Her modelin bir zirvesi var. O noktadan sonra her adım hem daha pahalı hem daha zayıf.

En sert örnek Grok 4.7: Efor arttıkça skor 62.3’ten 51.4’e iniyor. Maliyet 2.7 katına çıkıyor.

## Daha çok düşünmek neden daha kötü?

Bu duruma aşırı düşünme (overthinking) deniyor. Model basit bir soruyu da uzun uzun düşünüyor. Doğru bulduğu cevabı yeniden sorguluyor. Bazen ilk doğru cevaptan uzaklaşıyor.

İnsanda da tanıdık bir durum. İyi bir ilk taslağı beş kez düzeltince çoğu zaman daha iyi olmuyor. Sadece daha uzun oluyor.

Bir de limit tarafı var. Abonelikle kullanıyorsan en üst mod limitini daha hızlı bitiriyor. API ile kullanıyorsan fatura büyüyor.

Bunu Claude’da kendim de gördüm. Max açıkken kısa bir metin düzeltmesi istedim. Model uzun uzun düşündü, cevap geç geldi ve istemediğim cümleleri de değiştirdi. Aynı isteği High’da verdim: Daha hızlı ve tam istediğim kadar düzeltti.

## Pratik kural: Varsayılan Medium veya High

Artık şöyle çalışıyorum: Günlük işlerde varsayılan **Medium veya High**. E-posta, özet, tablo, kod düzeltme, araştırma notu… Bu işlerin çoğu bu modda yeterince iyi çıkıyor.

**Max / XHigh**’ı yalnız gerçekten zor, tek seferlik bir problemde açıyorum. Açtığımda da sonucu High ile karşılaştırıyorum.

Max’i açmadan önce kendine şu üç soruyu sor:

1. High’da denedim ve sonuç yetmedi mi?
2. Bu tek seferlik bir iş mi, her gün tekrar eden bir iş değil mi?
3. Yanlış cevabın bedeli, 2–6 kat ek maliyetten büyük mü?

Üçüne de “evet” diyorsan Max’i aç. Değilse Medium veya High’da kal.

---

Daha çok düşünmek her zaman daha iyi sonuç demek değil. Doğru modu seçmek, en üst modu açmaktan daha çok işe yarıyor.
