# Ultimate Makro

![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6?style=flat-square)
![Version](https://img.shields.io/badge/S%C3%BCr%C3%BCm-v1.1.0-10B981?style=flat-square)
![Languages](https://img.shields.io/badge/Dil-TR%20%7C%20EN%20%7C%20RU-F59E0B?style=flat-square)
![Developer](https://img.shields.io/badge/Geli%C5%9Ftirici-Elapreid-18181B?style=flat-square)
![SHA256](https://img.shields.io/badge/B%C3%BCt%C3%BCnl%C3%BCk-SHA--256%20Verified-0284C7?style=flat-square)
[![VirusTotal](https://img.shields.io/badge/VirusTotal-66%2F69%20Temiz%20(Raporu%20G%C3%B6r)-10B981?style=flat-square)](https://www.virustotal.com/gui/file/5483bc7ea52e808bed0803b11e7a937aa9960c27661a1411cf499e589cd7a5fe)
![License](https://img.shields.io/badge/Telif-All%20Rights%20Reserved%20(%C2%A9%20Elapreid)-DC2626?style=flat-square)

**Ultimate Makro**, **Elapreid** tarafından geliştirilmiş; düşük gecikmeli fiziksel basılı tutma modu, RivaTuner tarzı oyun içi ekran üstü izleme göstergesi (**OSD**), sadece seçili pencerede çalışma kilidi, milisaniye (`MS`) ve `CPS` hız kontrolü, AFK kesintisiz devam özelliği, insansı tıklama motoru ve canlı CPS test alanı sunan modern bir Windows fare makrosu uygulamasıdır.

---

## İndirme ve Kurulum

1. Sağ taraftaki **[Releases](https://github.com/Elapreid/Ultimate-Makro/releases)** bölümünden en güncel **`UltimateMakro.exe`** (`v1.1.0`) dosyasını indirin.
2. Kurulum gerektirmez (*Portable*); doğrudan çift tıklayarak çalıştırabilirsiniz.
3. İlk açılışta Windows SmartScreen bilgi ekranı görünürse **"Ek bilgi" (*More info*) -> "Yine de çalıştır" (*Run anyway*)** seçeneğine tıklamanız yeterlidir.

### SHA-256 Dosya Doğrulama (*File Integrity Checksum — v1.1.0*)

İndirdiğiniz `UltimateMakro.exe` dosyasının değiştirilmemiş orijinal **Elapreid** sürümü (`v1.1.0`) olduğunu doğrulamak için resmi **[SHA256SUMS.txt](SHA256SUMS.txt)** değerini karşılaştırabilirsiniz:

| Dosya | Sürüm | Algoritma | Resmi Özüt (*Checksum*) |
| :--- | :--- | :--- | :--- |
| `UltimateMakro.exe` | `v1.1.0` | **SHA-256** | `5483bc7ea52e808bed0803b11e7a937aa9960c27661a1411cf499e589cd7a5fe` |

Windows Komut İstemi (*CMD*) veya PowerShell üzerinden doğrulamak için:
```powershell
certutil -hashfile UltimateMakro.exe SHA256
```

---

## Resmi VirusTotal Güvenlik Raporu ve Şeffaflık Açıklaması (`v1.1.0`)

Kullanıcı güveni için `UltimateMakro.exe` (`v1.1.0`, SHA-256: `5483bc7ea52e808bed0803b11e7a937aa9960c27661a1411cf499e589cd7a5fe`) dosyasının güncel canlı **VirusTotal** tarama sonucu şeffaf olarak aşağıda paylaşılmıştır:

- **Canlı VirusTotal Raporu (`v1.1.0`):** **[VirusTotal Raporunu Görüntüle (66 / 69 Temiz)](https://www.virustotal.com/gui/file/5483bc7ea52e808bed0803b11e7a937aa9960c27661a1411cf499e589cd7a5fe)**
- **Büyük Güvenlik Motorlarının Tamamı Temiz (`Undetected`):**
  - **Microsoft Defender:** `Undetected (Temiz)`
  - **Kaspersky:** `Undetected (Temiz)`
  - **BitDefender:** `Undetected (Temiz)`
  - **ESET-NOD32:** `Undetected (Temiz)`
  - **Avast / AVG / Avira:** `Undetected (Temiz)`
  - **Google / CrowdStrike Falcon / SentinelOne / McAfee / Symantec / Sophos / Fortinet / Palo Alto Networks:** `Undetected (Temiz)`

### Neden 3 Yapay Zeka (ML) Motorunda Sezgisel Uyarı Görünüyor? (*False-Positive Analizi*)

69 güvenlik motorunun **66'sı dosyayı tamamen temiz** onaylarken (VirusTotal etiket özeti: `anomalous/machinelearning`), klasik virüs imza veritabanı yerine tahmini yapay zeka (*Machine Learning / Heuristic*) kullanan **3 yan motor** aşağıdaki teknik nedenlerle otomatik yanlış pozitif (*false-positive*) üretmektedir:

| Motor | Görünen Etiket | Neden Bu Uyarı Çıkıyor? (Teknik Sebep) |
| :--- | :--- | :--- |
| **Malwarebytes** | `MachineLearning/Anomalous.100%` | Gerçek bir virüs imzası değildir; `Anomalous` etiketi, bu `v1.1.0` derlemesinin yeni oluşturulmuş olduğunu ve Malwarebytes'ın ticari kurumsal yazılım veritabanında henüz geçmişi bulunmayan yeni bir `.exe` olduğunu belirtir. |
| **Tamiza** | `ML:MSIL/Generic.T5` | `ML:MSIL/Generic` (*Machine Learning .NET Generic*), bir fare makrosunun çalışmak için doğal olarak kullandığı Windows tıklama (`SendInput`), fiziksel basılı tutma algılama (`WH_MOUSE_LL`), aktif pencere kontrolü (`GetForegroundWindow`) ve isteğe bağlı *"Windows Başlangıcında Çalıştır"* kayıt defteri özelliklerini bir arada görmesinden kaynaklanır. |
| **SecureAge** | `Malicious` | Ücretli kurumsal sertifika otoritesi (*DigiCert / Sectigo*) yerine bireysel **`CN=Elapreid`** geliştirici sertifikası (*self-signed*) kullanıldığı için VirusTotal üzerindeki `invalid-signature` etiketine otomatik tepki verir. |

> **Özet:** Uygulama içerisinde hiçbir zararlı kod veya gizli servis bulunmamaktadır; pencereyi (`X`) kapattığınız anda Görev Yöneticisi üzerinden anında tamamen sonlanır.

---

## Öne Çıkan Özellikler

### 1. RivaTuner Tarzı Ekran Üstü İzleme Göstergesi (*OSD Overlay*) — YENİ!
- Sağ üstteki **Ayarlar (`⚙`)** menüsünden tek tıkla açıp kapatabileceğiniz, oyunların üzerinde anlık **CPS**, **Hedef Hız**, **Rekor (MAX) CPS**, **Toplam Tık**, **Makro Durumu** ve **Hedef Pencere / AFK Süresi** bilgilerini gösteren şeffaf telemetri ekranı.
- **4 Köşe Konum Seçimi:** `Sol Üst`, `Sağ Üst`, `Sol Alt` veya `Sağ Alt`.
- **%100 Tıklama Geçirgen (*Click-Through*):** Oyun içine enjekte olmadan (`WS_EX_TRANSPARENT`) çalışır; fare tıklamalarınızı engellemez ve oyunun odağını asla bozmaz.

### 2. Sadece Seçilen Pencerede Çalışma (*Target Window Lock*) — YENİ!
- Örneğin **Minecraft** seçtiğinizde makro **yalnızca Minecraft ekranı aktifken** çalışır; *Alt+Tab* ile Discord, tarayıcı veya masaüstüne geçtiğiniz anda otomatik **`Beklemede`** moduna geçerek yanlış tıklamaları önler.
- **`Pencere Seç ▾` Menüsü:** Açık tüm oyun ve pencereleri anlık listeleyip tek tıkla seçme imkanı.
- **`🎯 Yakala` (3 Saniye Sayacı):** Tam ekran oyunlara geçip aktif pencereyi otomatik kilitleme özelliği.

### 3. Fiziksel Basılı Tutma & Otomatik Modlar
- **Fareye Basılı Tut (`Hold Mouse`):** `F6` (veya atadığınız kısayol) ile modu hazır hale getirdiğinizde, seçtiğiniz fare tuşuna (**Sol**, **Sağ**, **Orta** veya **Sol+Sağ**) basılı tuttuğunuz sürece seri tıklar; parmağınızı çektiğiniz anda milisaniye gecikmeden durur.
- **Sürekli Otomatik (`Auto Toggle`):** Kısayola bir kez bastığınızda el değmeden sürekli otomatik tıklar, tekrar bastığınızda durur.
- **Kısayol Basılı Tut (`Hold Hotkey`):** Klavyeden bir tuşa veya farenin yan tuşlarına (**Mouse 4 / Mouse 5**) basılı tuttuğunuz sürece tıklar.

### 4. Hem CPS Hem Milisaniye (`MS`) Hız Kontrolü
- **CPS Modu (`1 – 200 CPS`):** Saniyedeki tıklama sayısını kaydırıcı, hızlı seçim butonları (`10 / 15 / 25 / 50 / 100`) veya sayı kutusuyla belirleyin.
- **MS Aralığı Modu (`5 ms – 60.000 ms`):** Kaç milisaniyede bir tıklama yapılacağını (örneğin her `50 ms`, `500 ms` veya `2500 ms`'de bir tık) tam milisaniye hassasiyetiyle ayarlayın.

### 5. AFK Kesintisiz Devam Modu & İnsansı Tıklama (*Humanizer*)
- **AFK Devam Modu:** Uyku ve ekran kilidi önleyici, **Anti-AFK mikro fare kıpırdatma** ve otomatik durdurma zamanlayıcısı (`∞`, `15m`, `30m`, `1h`, `2h`) + canlı `AFK: 00:00:00` sayacı.
- **İnsansı Tıklama:** Çan eğrisi (*Gaussian*) dağılımı (`Hafif ±10%`, `Doğal ±20%`, `Yoğun ±35%`), gerçekçi parmak basılı kalma süresi ve ritim dalgası.

### 6. Ayrı CPS Testi Bölmesi, Temalar & Çoklu Dil
- **Ayrı `CPS Testi` Sekmesi:** **Anlık CPS**, **Rekor CPS**, **Toplam Tık** kartları ve özel test alanı.
- **Siyah / Beyaz Tema & `TR | EN | RU` Dil Seçeneği:** Anında tema ve Türkçe, İngilizce, Rusça dil geçişi.
- **Sistem Ayarları (`⚙`):** Windows başlangıcında otomatik çalıştırma ve kapatıldığında (`X`) Görev Yöneticisi'nden anında tam kapanış (veya seçime bağlı sistem tepsisinde arka planda çalışma).

---

## English Overview

**Ultimate Makro** (developed by **Elapreid**) is a lightweight, portable Windows mouse macro, RivaTuner-style OSD overlay, AFK assistant, and live CPS tester.
- **New in v1.1.0:** Click-through **RivaTuner-style On-Screen HUD Overlay (OSD)** (`Top-Left / Top-Right / Bottom-Left / Bottom-Right`) and **Target Window Lock** (e.g., auto-click only inside Minecraft and auto-pause on Alt+Tab).
- **Modes & Speed:** Physical Hold-to-Click, Auto-Toggle, Hold-Hotkey, hands-free AFK Mode, **CPS (`1–200`)** & **Millisecond (`5–60,000 ms`)** modes, Gaussian Humanizer, Black/White themes, and **TR / EN / RU** languages.

## Краткое описание (Русский)

**Ultimate Makro** (разработчик: **Elapreid**) — компактный макрос для мыши, экранный мониторинг (OSD), AFK-помощник и тестер CPS для Windows.
- **Новое в v1.1.0:** Экранный оверлей **RivaTuner OSD** с выбором угла экрана и **привязка к выбранному окну** (например, работа только в Minecraft с авто-паузой при Alt+Tab).

---

## Telif Hakkı ve Lisans (Copyright & Proprietary License)

Bu yazılım **açık kaynak değildir** ve **MIT/GPL gibi kopyalama izni veren lisanslara tabi değildir**.
Tüm telif ve mülkiyet hakları **Elapreid**'e aittir (**All Rights Reserved / Tüm Hakları Saklıdır**).

- İzinsiz kopyalanması, başka sitelerde yeniden paylaşılması, satılması, değiştirilmesi, tersine mühendislik (*reverse engineering*) uygulanması ve **Elapreid** geliştirici damgasının kaldırılması kesinlikle yasaktır.
- Resmi telif ve kullanım koşulları belgesi için: **[LICENSE](LICENSE)**

**Copyright © 2026 [Elapreid](https://github.com/Elapreid). All rights reserved.**
