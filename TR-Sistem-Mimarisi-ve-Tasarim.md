← [Ana Sayfa](./TR-Home)

# Sistem Mimarisi ve Tasarım

## Genel Bakış
Sistem, frontend, backend ve yapay zekâ bileşenlerinin birbirinden
ayrıldığı modüler bir mimari kullanılarak tasarlanmıştır. Bu yapı,
sistemin bakımını kolaylaştırmakta, ölçeklenebilirliğini artırmakta ve
ileride yapılabilecek geliştirmeler için esneklik sağlamaktadır.

##
![system_architecture](https://github.com/user-attachments/assets/dede4f9d-d6d8-4b2f-8b3c-17f33fbdb64c)
##


## Yüksek Seviyeli Mimari
Platform aşağıdaki ana bileşenlerden oluşmaktadır:

- Frontend Katmanı
- Backend Katmanı
- Yapay Zekâ / Öneri Modülü
- Veri Depolama Katmanı

## Frontend
Frontend bileşeni kullanıcı etkileşiminden sorumludur. Temel görevleri
şunlardır:
- Kullanıcı tercihlerini toplamak
- Kişiselleştirilmiş yemek önerilerini görüntülemek
- Kullanıcı dostu bir arayüz sunmak

## Backend
Backend, frontend ile yapay zekâ modülü arasında aracı bir katman olarak
çalışmaktadır. Sorumlulukları arasında:
- API isteklerini yönetmek
- Kullanıcı verilerini işlemek
- Öneri taleplerini koordine etmek
- Yapay zekâ modülü ile entegrasyonu sağlamak

## Yapay Zekâ / Öneri Modülü
Yapay zekâ modülü sistemin çekirdek bileşenidir. Bu modül:
- Kullanıcı ve yemek verilerini işler
- Öneri algoritmalarını uygular
- Kişiselleştirilmiş yemek önerileri üretir

## Planlanan Teknoloji Altyapısı
- Frontend: Web tabanlı kullanıcı arayüzü çatısı
- Backend: RESTful API mimarisi
- Build Aracı: Gradle
- Versiyon Kontrolü: Git ve GitHub

Bu mimari yapı, başlangıçta oluşturulan depo (repository) yapısına da
yansıtılmış olup frontend ve backend modülleri planlanan tasarıma uygun
şekilde oluşturulmuştur.

← [Ana Sayfa](./TR-Home)