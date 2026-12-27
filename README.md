# Ultimate Makro

![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6?style=flat-square)
![Version](https://img.shields.io/badge/S%C3%BCr%C3%BCm-v1.2.0-10B981?style=flat-square)
![Languages](https://img.shields.io/badge/Dil-TR%20%7C%20EN%20%7C%20RU-F59E0B?style=flat-square)
![Developer](https://img.shields.io/badge/Geli%C5%9Ftirici-Elapreid-18181B?style=flat-square)
![SHA256](https://img.shields.io/badge/B%C3%BCt%C3%BCnl%C3%BCk-SHA--256%20Verified-0284C7?style=flat-square)
[![VirusTotal](https://img.shields.io/badge/VirusTotal-67%2F70%20Temiz%20(Raporu%20G%C3%B6r)-10B981?style=flat-square)](https://www.virustotal.com/gui/file/b351f586f7eae1140b266154de98a163f3afcc3490b66122d5d55dae8d4577e4)
![License](https://img.shields.io/badge/Telif-All%20Rights%20Reserved%20(%C2%A9%20Elapreid)-DC2626?style=flat-square)

**Ultimate Makro**, **Elapreid** tarafından geliştirilmiş; fiziksel basılı tutma modu, ekran üstü sürüklenebilir numaralı hedeflerle sıralı tıklama, çoklu tuş makro yuvaları, rastgele `WASD` ve doğal dalgalı fare çevirmeli gelişmiş **Anti-AFK** sistemi, acil durdurma tuşu (**Kill Switch**), oyun içi canlı izleme göstergesi (**OSD**), sadece seçili pencerede çalışma kilidi, `.umakro` profil yönetimi ve tek tıkla otomatik güncelleme sunan kapsamlı bir Windows fare ve otomasyon uygulamasıdır.

---

## İndirme, Kurulum ve Otomatik Güncelleme

1. Sağ taraftaki **[Releases](https://github.com/Elapreid/Ultimate-Makro/releases)** bölümünden en güncel **`UltimateMakro.exe`** (`v1.2.0`) dosyasını indirin.
2. Kurulum gerektirmez (*Portable*); doğrudan çift tıklayarak çalıştırabilirsiniz.
3. İlk açılışta Windows SmartScreen bilgi ekranı görünürse **"Ek bilgi" (*More info*) -> "Yine de çalıştır" (*Run anyway*)** seçeneğine tıklamanız yeterlidir.
4. **Tek Tıkla Otomatik Güncelleme:** `v1.2.0` ve sonrasında yeni bir sürüm yayınlandığında üst barda otomatik bildirim belirir; **`Şimdi Güncelle`** butonuna tek tıkla yeni sürüm `SHA-256` doğrulamalı olarak indirilir ve uygulama kendi kendini otomatik yeniler.

### SHA-256 Dosya Doğrulama (*File Integrity Checksum — v1.2.0*)

İndirdiğiniz `UltimateMakro.exe` dosyasının değiştirilmemiş orijinal **Elapreid** sürümü (`v1.2.0`) olduğunu doğrulamak için resmi **[SHA256SUMS.txt](SHA256SUMS.txt)** değerini karşılaştırabilirsiniz:

| Dosya | Sürüm | Algoritma | Resmi Özüt (*Checksum*) |
| :--- | :--- | :--- | :--- |
| `UltimateMakro.exe` | `v1.2.0` | **SHA-256** | `b351f586f7eae1140b266154de98a163f3afcc3490b66122d5d55dae8d4577e4` |

Windows Komut İstemi (*CMD*) veya PowerShell üzerinden doğrulamak için:
```powershell
certutil -hashfile UltimateMakro.exe SHA256
```

---

## Resmi VirusTotal Güvenlik Raporu ve Şeffaflık Açıklaması (`v1.2.0`)

Kullanıcı güveni için `UltimateMakro.exe` (`v1.2.0`, SHA-256: `b351f586f7eae1140b266154de98a163f3afcc3490b66122d5d55dae8d4577e4`) dosyasının güncel canlı **VirusTotal** tarama sonucu şeffaf olarak aşağıda paylaşılmıştır:

- **Canlı VirusTotal Raporu (`v1.2.0`):** **[VirusTotal Raporunu Görüntüle (67 / 70 Temiz)](https://www.virustotal.com/gui/file/b351f586f7eae1140b266154de98a163f3afcc3490b66122d5d55dae8d4577e4)**
- **Büyük Güvenlik Motorlarının Tamamı Temiz (`Undetected`):**
  - **Microsoft Defender:** `Undetected (Temiz)`
  - **Kaspersky:** `Undetected (Temiz)`
  - **BitDefender:** `Undetected (Temiz)`
  - **ESET-NOD32:** `Undetected (Temiz)`
  - **Avast / AVG / Avira:** `Undetected (Temiz)`
  - **Google / CrowdStrike Falcon / SentinelOne / McAfee / Symantec / Sophos / TrendMicro / Fortinet / Palo Alto Networks:** `Undetected (Temiz)`

### Neden 3 Sezgisel / Yapay Zeka (ML) Motorunda Uyarı Görünüyor? (*False-Positive Analizi*)

70 güvenlik motorunun **67'si dosyayı tamamen temiz** onaylarken, bilinen bir virüs imzası yerine tahmini yapay zeka ve sezgisel davranış analizi (*Machine Learning / Heuristic*) kullanan **3 yan motor** aşağıdaki teknik nedenlerle otomatik yanlış pozitif (*false-positive*) üretmektedir:

| Motor | Görünen Etiket | Neden Bu Uyarı Çıkıyor? (Teknik Sebep) |
| :--- | :--- | :--- |
| **Malwarebytes** | `MachineLearning/Anomalous.100%` | Gerçek bir zararlı yazılım imzası değildir; `Anomalous` etiketi, bu yeni `v1.2.0` derlemesinin yeni oluşturulmuş olduğunu ve Malwarebytes'ın kurumsal ticari yazılım veritabanında henüz geçmişi bulunmayan yeni bir `.exe` olduğunu belirtir. |
| **VirIT** | `Trojan.Win32.MSIL_Heur.A` | İsmindeki `MSIL_Heur` (*.NET Sezgisel Analiz*), uygulamanın makro ve Anti-AFK görevlerini yerine getirmek için mecburi olarak kullandığı Windows fare/klavye simülasyonu (`SendInput` ile tıklama + `WASD`), fiziksel basılı tutma yakalama (`WH_MOUSE_LL`) ve kendi kendini otomatik güncelleme özelliklerini bir arada görmesinden kaynaklanan genel sezgisel tahmindir. |
| **SecureAge** | `Malicious` | Ücretli kurumsal sertifika otoritesi (*DigiCert / Sectigo*) yerine bireysel **`CN=Elapreid`** geliştirici sertifikası (*self-signed*) kullanıldığı için VirusTotal üzerindeki `invalid-signature` etiketine otomatik tepki verir. |

> **Özet:** Uygulama içerisinde hiçbir zararlı kod veya gizli servis bulunmamaktadır; pencereyi (`X`) kapattığınız anda Görev Yöneticisi üzerinden anında ve tamamen sonlanır.

---

## Öne Çıkan Özellikler (`v1.2.0`)

### 1. Ekran Üstü Sıralı Tıklama (*Çoklu Hedef Otomasyonu*) — YENİ!
- **`Çoklu & Sıralı -> 🎯 Ekran Sıralı Tıklama`** sekmesinden **`+ Hedef Ekle`** butonuna basarak ekranınıza **`1`**, **`2`**, **`3`**... numaralı yuvarlak nişangah hedefleri yerleştirin ve istediğiniz koordinatlara sürükleyin.
- Her bir hedef için ayrı **bekleme süresi (`ms`)** ve **Sol / Sağ Tık** tipi belirleyin (hedefin üzerine sağ tıklayarak da değiştirebilirsiniz).
- Başlattığınız anda hedefler tıklama geçirgen (*click-through*) hale gelir; ister **sürekli sonsuz döngüde**, ister belirlediğiniz **tur sayısı** kadar sırayla tıklar.

### 2. Çoklu Tuş Makro Atama (*Birden Fazla Tuşta Eşzamanlı Makro*) — YENİ!
- **`⌨ Çoklu Tuş Makrosu`** bölmesinden ana makrodan bağımsız **3 ek yuva** (toplam **4 farklı tuş**) tanımlayın.
- Örneğin `Mouse 4` tuşuna `16 CPS Sol Tık`, `Mouse 5` tuşuna `20 CPS Sağ Tık`, `F7` tuşuna `250 MS Orta Tık` atayıp hepsini aynı anda kullanın.

### 3. Gelişmiş Anti-AFK: Rastgele `WASD` & Doğal Dalgalı Fare Çevirme — YENİ!
- **Rastgele `WASD` Modu:** Kaç saniyede bir basılacağını (`sn`) ve tuşun ne kadar basılı kalacağını (`ms`) siz belirleyin; her seferinde `W, A, S, D` tuşlarından rastgele birine 3B oyun uyumlu donanım koduyla (*ScanCode*) basar ve durdurulduğunda tuşu anında güvenli şekilde bırakır.
- **Robot Olmayan Dalgalı Sağ/Sol Fare Çevirme:** Sabit düz çizgi yerine insan bileğinin doğal S-dalgası kavisini ve yumuşak hızlanma/yavaşlama eğrisini taklit ederek kamerayı her seferinde tamamen rastgele yön, genişlik ve hızla sağa/sola çevirir.
- İster **`Oto Tıkla`** açıkken tıklamayla birlikte, ister tıklamayı kapatıp lobilerde yalnızca hareket ederek AFK kalın; bilgisayarın uyku ve ekran kilidini otomatik engeller.

### 4. Acil Durdurma Tuşu (*Kill Switch*) & Profil Yönetimi (`.umakro`) — YENİ!
- **Kill Switch (`Acil Dur: F12`):** Atadığınız acil durdurma tuşuna bastığınız salisede çalışan tüm makrolar, sıralı tıklamalar ve `WASD` hareketleri zorunlu olarak durdurulur.
- **Profil İçe / Dışa Aktarma (`.umakro`):** Tüm hızlarınızı, kısayollarınızı, çoklu tuş yuvalarınızı ve ekrana dizdiğiniz sıralı tıklama noktalarını tek dosyada kaydedip paylaşın veya geri yükleyin.

### 5. Oyun İçi Canlı İzleme Göstergesi (*OSD*) & Hedef Pencere Kilidi
- **Oyun İçi Canlı OSD:** Ayarlar (`⚙`) menüsünden açılıp `Sol Üst / Sağ Üst / Sol Alt / Sağ Alt` köşelerine sabitlenebilen, tıklamaları oyuna geçiren (*click-through*) canlı CPS, rekor ve durum ekranı.
- **Sadece Seçilen Pencerede Çalışma:** Örneğin **Minecraft** seçtiğinizde makro yalnızca o oyunda çalışır; *Alt+Tab* yaptığınız anda otomatik **`Beklemede`** moduna geçer.

### 6. Fiziksel Basılı Tutma, `CPS` / `MS` Kontrolü, İnsansı Tıklama & CPS Testi
- **Fiziksel Basılı Tutma (`Hold Mouse`):** Seçili fare tuşuna basılı tuttukça seri tıklar, parmağınızı çektiğiniz anda durur.
- **CPS (`1–200 CPS`) & Milisaniye (`5–60.000 ms`) Modları:** İster saniyedeki tık sayısını ister tam milisaniye aralığını seçin.
- **İnsansı Tıklama (*Humanizer*):** Çan eğrisi (*Gaussian*) dağılımı (`±10% / ±20% / ±35%`), gerçekçi parmak basış süresi ve ritim dalgası.
- **Ayrı `CPS Testi` Bölmesi, Siyah/Beyaz Tema & `TR | EN | RU` Dil Seçeneği.**

---

## English Overview

**Ultimate Makro v1.2.0** (developed by **Elapreid**) is an all-in-one Windows mouse macro, multi-target screen clicker, advanced Anti-AFK suite, in-game HUD overlay, and live CPS tester.
- **New in v1.2.0:** Draggable numbered **Screen Sequence Targets (`1, 2, 3...`)**, **Multi-Key Simultaneous Macro Slots**, **Random `WASD` + Organic Wavy Mouse Turning Anti-AFK**, **Emergency Kill Switch**, **Profile Import/Export (`.umakro`)**, and **1-Click SHA-256 Verified Self-Updater**.

## Краткое описание (Русский)

**Ultimate Makro v1.2.0** (разработчик: **Elapreid**) — многофункциональный макрос для мыши, автокликер по экранным точкам, продвинутый Анти-AFK, игровой OSD-мониторинг и тестер CPS для Windows.
- **Новое в v1.2.0:** Перетаскиваемые экранные цели (`1, 2, 3...`), мульти-клавиши, случайный **WASD** и естественный волнообразный поворот мыши для AFK, экстренный стоп (**Kill Switch**), профили `.umakro` и авто-обновление в один клик.

---

## Telif Hakkı ve Lisans (Copyright & Proprietary License)

Bu yazılım **açık kaynak değildir** ve **MIT/GPL gibi kopyalama izni veren lisanslara tabi değildir**.
Tüm telif ve mülkiyet hakları **Elapreid**'e aittir (**All Rights Reserved / Tüm Hakları Saklıdır**).

- İzinsiz kopyalanması, başka sitelerde yeniden paylaşılması, satılması, değiştirilmesi, tersine mühendislik (*reverse engineering*) uygulanması ve **Elapreid** geliştirici damgasının kaldırılması kesinlikle yasaktır.
- Resmi telif ve kullanım koşulları belgesi için: **[LICENSE](LICENSE)**

**Copyright © 2026 [Elapreid](https://github.com/Elapreid). All rights reserved.**
