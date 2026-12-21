---
title: GeoMinder Gizlilik Politikası
permalink: /geominder/gizlilik/
---

# GeoMinder Gizlilik Politikası

Son güncelleme: 21 Aralık 2026

GeoMinder; bir yere vardığınızda, bir yerden ayrıldığınızda ya da belirlediğiniz saatte hatırlatma yapan ve yolculukta durağınıza yaklaşınca alarm çalan bir uygulamadır. Uygulama ücretsizdir ve Google AdMob aracılığıyla reklam (banner) gösterir; uygulama içi satın alma yoktur. Bu politika, hangi bilgilerin nasıl kullanıldığını ve 6698 sayılı Kişisel Verilerin Korunması Kanunu (KVKK) kapsamındaki haklarınızı açıklar.

*English version below.*

## Veri sorumlusu

Saruhan Şentürk (geliştirici). İletişim: sarapps.support@gmail.com

## Kısaca

- Hatırlatıcılarınız, notlarınız, eklediğiniz fotoğraflar ve favori yerleriniz **yalnızca cihazınızda** saklanır. Hesap, giriş ya da analiz aracı yoktur; geliştiricinin bir sunucusu yoktur.
- Uygulama ücretsiz kalabilsin diye Google AdMob reklamları gösterilir. Reklam hizmeti, aşağıda anlatıldığı gibi reklam kimliği gibi bazı cihaz bilgilerini Google'a gönderir; hatırlatıcılarınız, notlarınız ve konumunuz reklam hizmetiyle paylaşılmaz.
- Konumunuz yalnızca hatırlatma ve alarmların çalışması için cihazda işlenir; geliştiriciye gönderilmez, kaydedilmez.
- Harita, yer arama ve toplu taşıma hatları için aşağıda adı geçen ücretsiz açık harita hizmetlerine istek gönderilir.

## Konum

- **Uygulama kullanılırken:** Haritada nerede olduğunuzu göstermek ve yakın yerleri aramak için.
- **Her zaman (arka planda):** Seçtiğiniz bölgeye girdiğinizi ya da çıktığınızı uygulama kapalıyken de fark edip hatırlatma gösterebilmek için. Android, bu bölgeleri cihazın kendi konum hizmetiyle (geofence) izler.
- **Yolculuk modu:** Bir yolculuk başlattığınızda, durağınıza kalan mesafeyi kalıcı bir bildirimde göstermek ve yaklaşınca alarm çalmak için ön planda konum takibi yapılır. Yolculuk bitince ya da siz durdurunca takip sona erer.

Konum geçmişi tutulmaz. Konumunuz geliştiriciye gönderilmez ve uygulama tarafından reklam hizmetine verilmez (reklam hizmetinin IP adresinden çıkardığı yaklaşık konum için aşağıdaki "Reklamlar" bölümüne bakın).

## Kullanılan dış hizmetler

Uygulama bu hizmetlere yalnızca ilgili özelliği kullandığınızda, şifreli bağlantı (HTTPS) üzerinden istek gönderir. Hiçbir istekte adınız, hesabınız ya da cihaz kimliğiniz yer almaz; her internet isteğinde olduğu gibi IP adresiniz hizmeti işleten tarafından görülür.

- **OpenFreeMap** (harita görüntüleri): Haritada baktığınız bölgenin harita parçaları indirilir. https://openfreemap.org
- **Photon / Komoot** (yer arama): Arama kutusuna yazdığınız metin ve sonuçları size yakın sıralamak için yaklaşık konumunuz gönderilir. Bu bilgi yalnızca arama sonucunu üretmek için anlık olarak işlenir. https://photon.komoot.io
- **OpenStreetMap Overpass API** (toplu taşıma hatları): Durak seçtiğinizde, o durağın konumu gönderilerek oradan geçen hatlar sorgulanır. https://overpass-api.de (yedek sunucu: maps.mail.ru)

## Reklamlar (Google AdMob)

Uygulama, ana listede ve hatırlatıcı detay ekranında Google AdMob aracılığıyla banner reklam gösterir. Alarm, yolculuk ve çalan alarm ekranlarında reklam yoktur.

Reklamların gösterilmesi, ölçülmesi ve kötüye kullanımın önlenmesi için Google Mobile Ads SDK'sı cihazınızdan şu bilgileri toplayabilir ve Google'a gönderebilir:

- **Reklam kimliği** (Android reklam kimliği) ve cihaz bilgileri (model, işletim sistemi sürümü, dil),
- **IP adresi** ve buradan çıkarılan yaklaşık konum (ülke/şehir düzeyinde),
- **Uygulama etkileşimleri** (reklamın gösterilmesi, tıklanması, uygulamanın açılması),
- **Tanılama bilgileri** (reklam yükleme hataları, performans).

Bu bilgiler geliştiriciye gelmez; Google tarafından işlenir. Google'ın verileri nasıl kullandığı: https://policies.google.com/technologies/partner-sites

Avrupa Ekonomik Alanı, Birleşik Krallık ve İsviçre gibi onay gereken bölgelerde, reklam verileri işlenmeden önce bir onay formu gösterilir. Seçiminizi Ayarlar → Reklam gizlilik tercihleri bölümünden değiştirebilirsiniz.

Kişiselleştirilmiş reklamları kapatmak ya da reklam kimliğinizi sıfırlamak için: telefonun Ayarlar → Google → Reklamlar bölümü (Android sürümüne göre Ayarlar → Gizlilik → Reklamlar).

## Cihazda saklanan bilgiler

Hatırlatıcılar, notlar, kontrol listeleri, favori yerler, alarm ayarları ve uygulama tercihleri cihazınızdaki yerel veritabanında; notlara eklediğiniz fotoğraflar uygulamanın kendi klasöründe saklanır.

Android'in **otomatik yedekleme** özelliği açıksa bu veriler Google hesabınızdaki uygulama yedeğine alınabilir. Bu yedekleme Google tarafından yönetilir ve telefonun Ayarlar → Google → Yedekleme bölümünden kapatılabilir.

**Yedekleme dosyası:** Ayarlar'dan "Yedekle" derseniz hatırlatıcılarınız ve favori yerleriniz bir JSON dosyasına yazılır ve sizin seçtiğiniz yere (ör. dosyalar, e-posta, bulut) paylaşılır. Dosyanın nereye gideceğine siz karar verirsiniz.

## İzinler

- **Konum (yaklaşık, hassas, arka planda):** Yukarıda açıklanan hatırlatma, alarm ve harita özellikleri için.
- **Bildirimler:** Hatırlatmaları ve alarmları göstermek için.
- **Tam ekran alarm, tam zamanlı alarm, diğer uygulamaların üzerinde gösterme:** Zamanlı hatırlatmaların ve durak alarmının telefon kilitliyken de tam zamanında, tam ekran çalabilmesi için.
- **Ön plan hizmeti (konum, medya oynatma):** Yolculuk modunda konum takibi ve çalan alarm sesinin kesilmemesi için.
- **Pil optimizasyonunu yok sayma (isteğe bağlı):** Bazı telefonlarda alarmların geç kalmaması için; siz izin verirseniz.
- **Kamera ve fotoğraflar (isteğe bağlı):** Notlarınıza fotoğraf eklemek için. Fotoğraflar cihazda kalır.
- **Cihaz yeniden başlatıldığında çalışma:** Telefon yeniden başladığında hatırlatma ve alarmları yeniden kurmak için.
- **İnternet:** Harita, yer arama, toplu taşıma hatları ve reklamlar için.
- **Reklam kimliği:** Reklamlar için (yukarıya bakın).
- **Titreşim:** Alarm ve dokunsal geri bildirim için.

## Yurt dışına aktarım

Yer arama, harita ve toplu taşıma istekleri, yukarıdaki hizmetlerin Türkiye dışındaki sunucularında işlenebilir. Bu aktarım, ilgili özelliğin çalışması için gereklidir ve yalnızca siz o özelliği kullandığınızda gerçekleşir. Reklam verileri Google LLC ve bağlı şirketleri tarafından Türkiye dışındaki sunucularda işlenebilir; bu aktarım reklam hizmetinin sunulabilmesi için gereklidir ve Google'ın veri işleme koşullarına tabidir.

## KVKK kapsamındaki haklarınız

KVKK'nın 11. maddesi uyarınca; kişisel verilerinizin işlenip işlenmediğini öğrenme, işlenmişse bilgi talep etme, işlenme amacını ve amacına uygun kullanılıp kullanılmadığını öğrenme, aktarıldığı üçüncü kişileri bilme, eksik veya yanlış işlenmişse düzeltilmesini, silinmesini ya da yok edilmesini isteme ve zarara uğramanız hâlinde giderilmesini talep etme haklarına sahipsiniz. Taleplerinizi yukarıdaki iletişim adresine iletebilirsiniz. Geliştirici sizinle ilgili hiçbir veriyi kendi sunucusunda tutmadığı için bu talepler çoğunlukla cihazınızdaki verilerle ilgilidir. Google tarafından işlenen reklam verileri için Google'a da başvurabilirsiniz.

## Verilerin silinmesi

Bir hatırlatıcıyı ya da fotoğrafı uygulama içinden silebilirsiniz. Uygulamayı kaldırdığınızda ya da uygulama verilerini temizlediğinizde tüm veriler cihazdan silinir. Sizin oluşturduğunuz yedekleme dosyalarını siz silersiniz.

## Çocuklar

GeoMinder çocuklara yönelik değildir ve bilerek çocuklardan veri toplamaz.

## Değişiklikler

Bu politika değişirse güncel hâli bu sayfada yayımlanır ve "Son güncelleme" tarihi değişir.

---

# GeoMinder Privacy Policy

Last updated: 21 December 2026

GeoMinder reminds you when you arrive at or leave a place, or at a time you choose, and rings an alarm when you are getting close to your stop on a trip. The app is free and shows banner ads through Google AdMob; there are no in-app purchases.

## Data controller

Saruhan Şentürk (developer). Contact: sarapps.support@gmail.com

## Summary

- Your reminders, notes, attached photos and favourite places are stored **only on your device**. There are no accounts, sign-in or analytics, and the developer runs no server.
- To keep the app free, it shows Google AdMob ads. The ad service sends some device information, such as the advertising ID, to Google as described below; your reminders, notes and location are not shared with it.
- Your location is processed on the device only to make reminders and alarms work. It is never sent to the developer and never stored as a history.
- The map, place search and transit lines use the free open map services listed below.

## Location

- **While using the app:** to show where you are on the map and to search for places near you.
- **All the time (background):** to notice when you enter or leave a place you picked and show the reminder even when the app is closed. Android watches these areas with its own location service (geofencing).
- **Trip mode:** when you start a trip, the app tracks location in the foreground to show the remaining distance in an ongoing notification and ring an alarm as you approach your stop. Tracking ends when the trip ends or you stop it.

No location history is kept. Your location is never sent to the developer and the app does not pass it to the ad service (for the approximate location the ad service derives from your IP address, see "Ads" below).

## Third-party services

The app contacts these services only when you use the related feature, over an encrypted (HTTPS) connection. No request contains your name, an account or a device identifier; as with any internet request, the operator of the service sees your IP address.

- **OpenFreeMap** (map images): map tiles for the area you are viewing are downloaded. https://openfreemap.org
- **Photon / Komoot** (place search): the text you type and your approximate location, used to rank results near you, are sent and processed only to return search results. https://photon.komoot.io
- **OpenStreetMap Overpass API** (transit lines): when you pick a stop, the stop's location is sent to find the lines serving it. https://overpass-api.de (fallback: maps.mail.ru)

## Ads (Google AdMob)

The app shows banner ads through Google AdMob on the main list and on reminder detail screens. There are no ads on alarm, trip or ringing-alarm screens.

To show and measure ads and prevent abuse, the Google Mobile Ads SDK may collect the following from your device and send it to Google:

- **Advertising ID** (Android advertising ID) and device information (model, OS version, language),
- **IP address** and an approximate location derived from it (country/city level),
- **App interactions** (ad impressions, clicks, app opens),
- **Diagnostics** (ad loading errors, performance).

This information does not reach the developer; it is processed by Google. How Google uses data: https://policies.google.com/technologies/partner-sites

In regions where consent is required, such as the European Economic Area, the UK and Switzerland, a consent form is shown before ad data is processed. You can change your choice in Settings → Ad privacy choices.

To turn off personalised ads or reset your advertising ID: your phone's Settings → Google → Ads (or Settings → Privacy → Ads, depending on the Android version).

## Data stored on your device

Reminders, notes, checklists, favourite places, alarm settings and preferences are kept in a local database on your device; photos you attach to notes are kept in the app's own folder. If Android's **automatic backup** is on, this data may be included in your Google account's app backup; you can turn this off in Settings → Google → Backup.

**Backup file:** if you choose "Back up" in Settings, your reminders and favourite places are written to a JSON file and shared to the place you pick (files, email, cloud, etc.). You decide where that file goes.

## Permissions

- **Location (approximate, precise, background):** for the reminder, alarm and map features described above.
- **Notifications:** to show reminders and alarms.
- **Full-screen alarm, exact alarms, display over other apps:** so time reminders and the stop alarm ring on time, full screen, even when the phone is locked.
- **Foreground service (location, media playback):** for location tracking in trip mode and so a ringing alarm is not cut off.
- **Ignore battery optimisation (optional):** so alarms are not delayed on some phones, only if you allow it.
- **Camera and photos (optional):** to add photos to your notes. Photos stay on the device.
- **Run at startup:** to restore reminders and alarms after the phone restarts.
- **Internet:** for the map, place search, transit lines and ads.
- **Advertising ID:** for ads (see above).
- **Vibration:** for alarms and haptic feedback.

## Deleting your data

You can delete any reminder or photo in the app. Uninstalling the app or clearing its data removes everything from the device. Backup files you created are yours to delete.

## Children

GeoMinder is not directed at children and does not knowingly collect data from them.

## Changes

If this policy changes, the current version is published on this page and the "Last updated" date changes.
