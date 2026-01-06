← [Ana Sayfa](./TR-Home)

# Sistem Mimarisi ve Tasarımı

## Genel Bakış
Sistem; frontend, backend ve yapay zekâ bileşenlerinin birbirinden ayrıldığı
modüler bir mimari yaklaşım kullanılarak tasarlanmıştır. Bu yapı, sistemin
bakımını kolaylaştırmakta, ölçeklenebilirliğini artırmakta ve ileride
yapılabilecek geliştirmeler için yüksek düzeyde esneklik sağlamaktadır.
Her bileşen, diğerlerinden bağımsız olarak geliştirilebilir ve güncellenebilir
şekilde planlanmıştır.

---

## Yüksek Seviyeli Mimari
Platform aşağıdaki ana bileşenlerden oluşmaktadır:

- Frontend Katmanı  
- Backend Katmanı  
- Yapay Zekâ / Öneri Modülü  
- Veri Depolama Katmanı  

Bu bileşenler arasındaki etkileşim, aşağıda verilen yüksek seviyeli sistem
mimarisi diyagramında gösterilmektedir.

![System Architecture Diagram](https://github.com/user-attachments/assets/dede4f9d-d6d8-4b2f-8b3c-17f33fbdb64c)

*Şekil 1. Frontend, backend, yapay zekâ öneri modülü ve veri depolama katmanı
arasındaki etkileşimi gösteren yüksek seviyeli sistem mimarisi.*

---

## Frontend
Frontend bileşeni, kullanıcı ile sistem arasındaki etkileşimi sağlayan
katmandır. Temel görevleri şunlardır:
- Kullanıcı tercihlerini ve diyet bilgilerini toplamak
- Kişiselleştirilmiş yemek önerilerini kullanıcıya sunmak
- Kullanıcı dostu ve duyarlı (responsive) bir arayüz sağlamak

Frontend katmanı, backend ile RESTful API çağrıları üzerinden iletişim kurmakta
olup doğrudan yapay zekâ modülü veya veritabanı ile etkileşime girmez.

---

## Backend
Backend, frontend ile yapay zekâ öneri modülü arasında aracı bir katman olarak
çalışmaktadır. Başlıca sorumlulukları şunlardır:
- Frontend’den gelen API isteklerini yönetmek
- Kullanıcı verilerini ve tercihlerini işlemek
- Öneri taleplerini koordine etmek
- Yapay zekâ modülü ile HTTP tabanlı API’ler aracılığıyla iletişim kurmak

Bu tasarım sayesinde iş mantığı ve veri işleme süreçleri backend katmanında
merkezileştirilmiş olmaktadır.

---

## Yapay Zekâ / Öneri Modülü
Yapay zekâ modülü, sistemin çekirdek zekâ bileşenini temsil etmektedir. Backend
üzerinden erişilen bağımsız bir yapı olarak tasarlanmıştır.

Bu modülün temel görevleri şunlardır:
- Kullanıcı tercihleri ve mevcut malzeme verilerinin işlenmesi
- Öneri algoritmalarının veya yapay zekâ tabanlı modellerin uygulanması
- Kişiselleştirilmiş yemek önerilerinin üretilmesi

Modüler mimari sayesinde yapay zekâ modülü, sistemin diğer bileşenlerini
etkilemeden gelecekte geliştirilebilir veya farklı bir modelle
değiştirilebilir.

---

## Sistem İş Akışı
Sistem iş akışı, kullanıcının frontend arayüzü üzerinden tercihlerini ve mevcut
malzemelerini girmesiyle başlar. Frontend bu verileri backend’e iletir. Backend,
gelen girdileri işler ve yapay zekâ öneri modülü için yapılandırılmış bir istek
oluşturur.

Yapay zekâ modülü, bu isteği değerlendirerek kişiselleştirilmiş yemek
önerilerini üretir. Üretilen sonuçlar backend tarafından işlenerek frontend’e
geri gönderilir ve kullanıcıya sunulur.

Bu sürecin adım adım akışı aşağıdaki diyagramda gösterilmektedir.

![System Workflow Diagram](https://github.com/user-attachments/assets/95ff74c0-f1a8-43c2-af35-2030fc05acf5)

*Şekil 2. Kullanıcı girdisinden başlayarak yapay zekâ tabanlı önerinin
üretilmesine kadar olan sistem iş akışı.*

---

## Planlanan Teknoloji Altyapısı
- Frontend: Web tabanlı kullanıcı arayüzü çatısı  
- Backend: RESTful API mimarisi  
- Build Aracı: Gradle  
- Versiyon Kontrolü: Git ve GitHub  

Bu mimari yapı, başlangıçta oluşturulan depo (repository) yapısına da
yansıtılmış olup frontend ve backend modülleri planlanan tasarıma uygun
şekilde oluşturulmuştur.

← [Ana Sayfa](./TR-Home)
