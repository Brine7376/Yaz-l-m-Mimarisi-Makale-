# Yazılım-Mimarisi-Makale-
Yazılıma yeni başlayanlar için yazılım mimarisi notları ve örnekler.



# Yazılım Mimarisi 101: Kodlar Çorbaya Dönmesin! 🍜

Selam kanka, hoş geldin. Bugün seninle şu havalı duran ama aslında mantığı çok basit olan **"Yazılım Mimarisi"** (Software Architecture) konusunu masaya yatırıyoruz. Hiç teknik terimlere boğulmadan, sanki kahve içip sohbet ediyormuşuz gibi anlatacağım.

Hazırsan başlıyoruz! 🚀

---

## 🏗️ 1. Olayın Mantığı: Köpek Kulübesi mi, Gökdelen mi?

Bak şimdi, şöyle düşün: Bir köpek kulübesi yapacak olsan, plana projeye çok ihtiyacın olmaz, değil mi? Biraz tahta, çivi, çekiç alırsın, kafana göre girişersin. Yamuk olsa da köpek içinde yatar, sorun olmaz. 

Ama **50 katlı bir gökdelen** yapacaksan işler değişir kanka!
"Abi şuraya da bi balkon atayım, tuğlaları üst üste dizeyim hallederiz" diyemezsin. O bina ilk rüzgarda tepene yıkılır. Temeli nasıl olacak, kolonlar nereye gelecek, su boruları nereden geçecek... Hepsini önceden milim milim planlaman lazım.

İşte **Yazılım Mimarisi** de tam olarak bu. Projen büyüdükçe (yani gökdelene dönüştükçe) çökmesin, yavaşlamasın ve başkaları da kodu okuduğunda "bu ne biçim iş" demesin istiyorsan, bir mimariye ihtiyacın var.

---

## 🍝 2. Spagetti Koda Hayır! (Küçük Bir Örnek)

Mimarinin olayı, kodun "Spagetti"ye dönmesini engellemektir. Spagetti kod nedir? Her şeyin birbirine dolandığı, çatalı batırınca tabağın öbür ucunun oynadığı koddur.

**Kötü Senaryo (Spagetti):**
Diyelim ki bir "Giriş Yap" butonu kodluyorsun. Butona tıklandığında hem şifreyi kontrol edip, hem veritabanına bağlanıp, hem de ekrana "Hoş geldin" yazısını aynı fonksiyon içinde yazarsan geçmiş olsun.

```javascript
// Hepsini tek yere tıkıştırırsan (Yapma bunu!)
function girisYap(kullaniciAdi, sifre) {
    if(sifre == "1234") { // Kontrol burda
        db.baglan(); // Veritabanı burda
        ekran.yaz("Hoşgeldin " + kullaniciAdi); // Görünüm burda
        email.gonder("Giriş yapıldı"); // Bildirim burda
    }
}
```
Yarın öbür gün "E-mail değil de SMS atalım" dersen, gidip giriş yapma kodunu bozma riskin var.

**İyi Senaryo (Mimari Kafa):**
İşleri ayırırsın.
- Biri sadece kontrol eder. (Auth Manager)
- Biri sadece ekrana yazar. (UI Manager)
- Biri sadece veriyle uğraşır. (Database Manager)

Böylece "Lego" gibi parçaları söküp takabilirsin.

---

## 🎩 3. MVC Nedir, Niye Her Yerde Görüyorsun? 😏

Geldik işin en popüler kısmına: **MVC (Model - View - Controller)**.
Bunu yazılım dünyasının "kutsal üçlüsü" gibi düşünebilirsin. Her yerde karşına çıkar çünkü mantığı çok basittir.

Gel bunu **Restoran** örneğiyle anlayalım:

### 🥩 Model (Mutfak & Malzeme)
Burası verinin olduğu yer. Buzdolabındaki et, sebze, veritabanındaki kullanıcı bilgileri...
**Görevi:** "Ben sadece veriyi tutarım, nasıl piştiği veya sunulduğu beni ilgilendirmez."

### 🎨 View (Tabak & Sunum)
Burası kullanıcının gördüğü yer. Yani tabağın süsü, menünün tasarımı, web sitesindeki o güzel butonlar...
**Görevi:** "Ben sadece müşteriye (kullanıcıya) güzel görünürüm. Mutfağın ne kadar karışık olduğu umrumda değil."

### 🤵 Controller (Garson)
İşte kilit adam bu! Müşteri (Kullanıcı) ile Mutfak (Model) arasındaki köprüdür.
1. Müşteri siparişi verir (Butona tıklar).
2. Garson (Controller) siparişi alır, mutfağa (Model) "Bana köfte ver" der.
3. Mutfaktan gelen köfteyi alır, süsler püsler (View) ve müşteriye sunar.

**Neden Harika?**
Çünkü aşçı hastalanırsa garsonu değiştirmene gerek kalmaz! Ya da tabakları değiştirmek istersen mutfağı yıkmana gerek yoktur. Herkesin işi ayrıdır.

---

## ⚔️ 4. Devlerin Savaşı: Monolith vs Microservices

Son olarak bu iki terimi de duyarsın, şekil olsun diye anlatıyorum:

### 🗿 Monolithic (Tek Parça Dev)
Eskiden her şey böyleydi. Tüm uygulama tek bir blok halinde.
*   **Örnek:** Tost makinesi. Isıtıcısı, kablosu, düğmesi hepsi birleşik. Bozulursa komple servise gider.
*   **Avantajı:** Yönetmesi kolaydır, tek parça indirir kurarsın.
*   **Dezavantajı:** Hantaldır. Ufacık bir yeri değiştirmek için koca sistemi yeniden başlatman gerekir.

### 🐝 Microservices (Arı Kovanı)
Bu da modern dünyanın göz bebeği. İşi minik minik parçalara bölmek.
*   **Örnek:** Spotify. "Çalma listeleri" ayrı bir program, "Arama çubuğu" ayrı bir program, "Ödeme ekranı" ayrı bir program. Ama sen tek bir uygulama sanıyorsun.
*   **Avantajı:** Bir parça (mesela arama kısmı) çökerse, müzik çalmaya devam eder. Site komple gitmez.
*   **Dezavantajı:** Yönetmesi zordur, 50 tane ayrı parçayı koordine etmek babayiğitlik ister.

---

## 🏁 Son Söz

Bak bu işin "en doğrusu" yok kanka.
Eğer arkadaşlarına şaka uygulaması yapıyorsan mimari kasmana gerek yok, dal gitsin.
Ama milyonlarca kullanıcısı olacak bir proje yapıyorsan, o zaman o gökdelenin planını (mimarisini) çizmek zorundasın.

Kafanda bir ışık yandıysa ne mutlu bana! Kodlamaya devam, hata yapmaktan korkma! 🚀
