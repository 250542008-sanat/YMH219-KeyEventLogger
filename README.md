# YMH219-KeyEventLogger
Kısa Açıklama: C# Windows Forms kullanılarak geliştirilmiş; yalnızca kendi penceresi aktifken basılan tuşları zaman damgasıyla listeleyen ve kayıtları `.txt` dosyasına aktarabilen eğitsel tuş olay kaydedicisi.

## Kullanılan Teknolojiler
- C# / .NET Windows Forms
## Kurulum ve Çalıştırma Adımları

1. Bu depoyu yerel bilgisayarınıza klonlayın:
   `git clone https://github.com/250542008-sanat/YMH219-KeyEventLogger.git`
2. Proje klasörüne girin ve `NTP-KeyEventLogger.sln` dosyasını Visual Studio ile açın.
3. Üst menüden "Başlat" (Start) butonuna basarak veya `F5` tuşu ile uygulamayı derleyip çalıştırın.

## Uygulamanın Temel Özellikleri

* **Anlık Tuş Yakalama:** `KeyDown` eventi kullanılarak klavyeden basılan tuşları anında tespit etme.
* **Zaman Damgası:** Yakalanan her tuşu, basıldığı saat ve dakika bilgisiyle birlikte ListBox üzerinde gösterme.
* **Oturum Yönetimi:** Kayıt işlemini başlatma, durdurma ve ekrandaki listeyi temizleme butonları.
* **Dosyaya Kaydetme (StreamWriter):** Elde edilen tuş verilerini programın çalıştığı dizine `TusKayitlari.txt` adında bir metin belgesi olarak kalıcı şekilde kaydetme.

## Bilinen Sınırlamalar / Geliştirme Notları

- Uygulama yalnızca kendi penceresi odaklandığında (aktifken) tuş olaylarını yakalar; arka planda sistem geneli dinleme yapmaz.
- Kayıtlar uygulamanın çalıştığı dizindeki `.txt` dosyasına kaydedilir.

## Ekran Görüntüleri

<img width="1470" height="956" alt="Ekran Resmi 2026-11-16 15 13 26" src="https://github.com/user-attachments/assets/0005dd7c-dcff-4450-986e-105392894769" />


<img width="1470" height="956" alt="Ekran Resmi 2026-11-16 15 13 37" src="https://github.com/user-attachments/assets/69ee2746-374e-477b-85d1-2bec8a9758b9" />


## Geliştirici
Mustafa Şahingöz - 250542008
