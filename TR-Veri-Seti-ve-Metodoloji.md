← [Ana Sayfa](./TR-Home)


# Veri Seti ve Metodoloji (Planlanan)

## Veri Seti Tanımı
Sistem, kullanıcı tarafından sağlanan veriler ile kamuya açık beslenme
veri setlerinin bir kombinasyonunu kullanacaktır.

### Planlanan Veri Türleri
- Kullanıcı tercihleri (örneğin sevilen/sevilmeyen yiyecekler)
- Diyet kısıtlamaları
- Yemeklere ait besin değerleri (kalori, protein, karbonhidrat vb.)

### Veri Kaynakları
- Kamuya açık beslenme veri setleri
- Manuel olarak derlenmiş yemek veri setleri
- Kullanıcı girdileri

---

## Veri Ön İşleme
Planlanan veri ön işleme adımları aşağıdaki gibidir:
- Eksik veya tutarsız verilerin ele alınması
- Sayısal besin değerlerinin normalize edilmesi
- Kategorik özelliklerin kodlanması
- Model girdileri için özellik seçimi

---

## Öneri Metodolojisi
Proje kapsamında, kullanıcı tercihleri ile yemek özelliklerini eşleştirmeye
odaklanan içerik tabanlı veya hibrit bir öneri yaklaşımının benimsenmesi
planlanmaktadır.

Kullanıcı tercihleri ve diyet kısıtlamaları, yemek ve malzeme özellikleri ile
karşılaştırılarak kişiselleştirilmiş öneriler üretilmesi hedeflenmektedir.
Seçilen metodoloji, CENG 408 aşamasında makine öğrenmesi veya derin öğrenme
tabanlı modellerin entegrasyonuna olanak sağlayacak şekilde modüler olarak
tasarlanmıştır.

---

## Öneri Süreci (Recommendation Pipeline)
Bu bölüm, kullanıcı girdilerinden başlayarak kişiselleştirilmiş yemek
önerilerinin üretilmesine kadar olan uçtan uca öneri sürecini açıklamaktadır.

Süreç, kullanıcının diyet tercihleri, alerjileri ve mevcut malzemeleri gibi
bilgileri sisteme girmesiyle başlar. Bu bilgiler ilk olarak backend katmanında
işlenir ve filtrelenir. Ardından, ilgili yemek ve besin verileri hazırlanarak
yapay zekâ öneri modülüne iletilir.

Yapay zekâ modülü, belirlenen öneri mantığını uygulayarak kişiselleştirilmiş
yemek önerilerini üretir. Üretilen sonuçlar backend tarafından uygun formatta
düzenlenir ve frontend katmanına aktarılır. Son olarak, öneriler kullanıcıya
sunulur.

![Recommendation Pipeline Diagram](https://github.com/user-attachments/assets/90c80691-1739-48a2-9649-40740a7fb52d)
*Şekil 3. Veri ön işleme, yapay zekâ tabanlı öneri üretimi ve sonuçların
kullanıcıya sunulmasını gösteren öneri süreci.*

---

## Değerlendirme Metrikleri (Planlanan)
Öneri sisteminin etkinliğinin değerlendirilmesi için aşağıdaki metriklerin
kullanılması planlanmaktadır:
- Precision@K
- Recall@K
- Kullanıcı memnuniyeti metrikleri (isteğe bağlı)

CENG 407 aşamasında bu bölüm, planlanan metodolojiyi temsil etmektedir.
Nihai uygulama, değerlendirme sonuçları ve performans analizleri CENG 408
aşamasında sunulacaktır.

