# YMH 219 - Flappy Bird Oyunu

* **Öğrenci Adı Soyadı:** Hayrunnisa Ekinci
* **Öğrenci Numarası:** 240541043
* **Ders:** YMH 219 - Görsel Programlama / Nesne Yönelimli Programlama

## Proje Hakkında

Bu proje, C# Windows Forms (.NET 10.0) kullanılarak geliştirilmiş; yerçekimi fiziği, engel üretimi, çarpışma algılama ve skor takibi mekaniklerini nesne yönelimli programlama (OOP) prensipleriyle modelleyen klasik bir **Flappy Bird** oyunudur.

## Kullanılan Teknoloji ve Kütüphaneler

* **Programlama Dili:** C#
* **Arayüz Çatısı:** Windows Forms (.NET 10.0)
* **Grafik & Oyun Döngüsü:** `System.Drawing` (`Graphics` GDI+ özel çizim, `DoubleBuffered` titreme önleme) ve `System.Windows.Forms.Timer` — harici NuGet paketi gerektirmez.

## Uygulamanın Temel Özellikleri

* **Kuş Fiziği (`Bird` Sınıfı):** Dikey konum, yerçekimi ivmesi (`YerCekimiUygula`) ve klavye tetiklemeli zıplama (`Zipla`) davranışları kapsüllenmiştir.
* **Dinamik Engel Sistemi (`PipePair` Sınıfı):** Üst ve alt boru çiftlerinin yatay akışı, rastgele geçiş boşluğu yüksekliği üretimi ve ekran dışı sıfırlama döngüsü yönetilir.
* **Oyun Motoru & Zorluk Artışı (`FlappyGameManager` Sınıfı):** `Rectangle.IntersectsWith` tabanlı çarpışma kontrolü, anlık skor hesaplama ve her 5 puanda boru hızını kademeli artıran dinamik zorluk sistemi içerir.
* **Akıcı Grafik Performansı ve Klavye Kontrolü:** `DoubleBuffered` aktif edilerek 20 ms (`50 FPS`) zamanlayıcı döngüsünde titreşimsiz oyun deneyimi ve **SPACE (Boşluk)** tuşuyla başlatma, zıplama ve yeniden başlatma desteği sağlanmıştır.

## Ekran Görüntüleri

### 1. Oyun Başlangıç ve Aktif Oynanış Görünümü
![Aktif Oynanış Ekranı](ekran1.png)

### 2. Skor İlerlemesi (`Skor: 1`) ve Oyun Sonu Yeniden Başlatma Görünümü
![Skor ve Oyun Sonu Ekranı](ekran2.png)

## Bilinen Sınırlamalar ve Geliştirme Notları

* Oyun fizik motoru sabit zaman aralıklı Windows Forms `Timer` bileşenine bağlı olduğu için çok düşük kare hızına sahip sistemlerde akıcılık farklılık gösterebilir.
* Yüksek skor kaydı yerel dosya sisteminde tutulduğu için farklı cihazlar arasında bulut senkronizasyonu bulunmamaktadır.
* İlerleyen sürümlerde farklı zorluk seviyeleri (boru hızı ve boşluk aralığı değişimi) ile ses efektleri eklenebilir.

## Kurulum ve Çalıştırma Adımları

1. **Depoyu Bilgisayarınıza İndirin (Clone):**
   - Terminal veya PowerShell üzerinde `git clone https://github.com/eknchayru403-afk/YMH219-FlappyBird.git` komutunu çalıştırın.
   - Alternatif olarak GitHub sayfasında sağ üstteki **Code** -> **Download ZIP** seçeneğiyle projeyi arşiv olarak indirip klasöre çıkartın.

2. **Visual Studio ile Açın:**
   - İndirdiğiniz klasörün içindeki `YMH219-FlappyBird.csproj` (veya `.slnx`) dosyasına çift tıklayarak projeyi **Visual Studio 2026** (.NET 10.0) ile açın.

3. **Projeyi Derleyin:**
   - Bu proje yalnızca .NET 10.0 ile yerleşik gelen `System.Drawing` ve `System.Windows.Forms` kütüphanelerini kullandığından harici bir NuGet paketi kurulumu gerekmez.
   - Üst menüden **Derle -> Çözümü Derle** (`Ctrl + Shift + B`) seçeneğiyle projenin hatasız derlendiğini doğrulayın.

4. **Uygulamayı Başlatın:**
   - Üst araç çubuğundaki yeşil **Başlat** butonuna tıklayın veya klavyeden **`F5`** tuşuna basın; oyun açıldığında **`SPACE`** tuşuyla kuşu kontrol edin.
