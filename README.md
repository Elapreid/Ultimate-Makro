# Ultimate Makro

![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6?style=flat-square)
![Version](https://img.shields.io/badge/S%C3%BCr%C3%BCm-v1.2.1-10B981?style=flat-square)
![DPI](https://img.shields.io/badge/DPI-Per--Monitor%20V2%20(2K%2F4K%20Multi--Mon)-38BDF8?style=flat-square)
![Languages](https://img.shields.io/badge/Dil-TR%20%7C%20EN%20%7C%20RU-F59E0B?style=flat-square)
![Developer](https://img.shields.io/badge/Geli%C5%9Ftirici-Elapreid-18181B?style=flat-square)
![SHA256](https://img.shields.io/badge/B%C3%BCt%C3%BCnl%C3%BCk-SHA--256%20Verified-0284C7?style=flat-square)
[![VirusTotal](https://img.shields.io/badge/VirusTotal-67%2F70%20Temiz%20(Raporu%20G%C3%B6r)-10B981?style=flat-square)](https://www.virustotal.com/gui/file/59a32e16a19ce809e0aee6952de57ce30161f295961699c50ca091fe1c90e759)
![License](https://img.shields.io/badge/Telif-All%20Rights%20Reserved%20(%C2%A9%20Elapreid)-DC2626?style=flat-square)

**Ultimate Makro**, **Elapreid** tarafından geliştirilmiş; **Sanal Fare & Sanal Klavye** motoru (*Sanal HID* + çoklu ekranlar için *Arka Plan Sanal Pencere* modu), **Çoklu Monitör & `Per-Monitor V2` Yüksek DPI** (2K / 4K / Ultrawide) ölçeklemesi, fiziksel basılı tutma modu, ekran üstü sürüklenebilir numaralı hedeflerle sıralı tıklama, çoklu tuş makro yuvaları, rastgele `WASD` ve doğal dalgalı fare çevirmeli gelişmiş **Anti-AFK** sistemi, acil durdurma tuşu (**Kill Switch**), oyun içi canlı izleme göstergesi (**OSD**), `.umakro` profil yönetimi ve tek tıkla otomatik güncelleme sunan düşük RAM tüketimli premium bir Windows otomasyon uygulamasıdır.

---

## İndirme, Kurulum ve Otomatik Güncelleme

1. Sağ taraftaki **[Releases](https://github.com/Elapreid/Ultimate-Makro/releases)** bölümünden en güncel **`UltimateMakro.exe`** (`v1.2.1`) dosyasını indirin.
2. Kurulum gerektirmez (*Portable* — `~277 KB`); doğrudan çift tıklayarak çalıştırabilirsiniz.
3. İlk açılışta Windows SmartScreen bilgi ekranı görünürse **"Ek bilgi" (*More info*) -> "Yine de çalıştır" (*Run anyway*)** seçeneğine tıklamanız yeterlidir.
4. **Tek Tıkla Otomatik Güncelleme:** Önceki bir sürümü (`v1.2.0` vb.) kullanan kişiler uygulamayı açtığında üst barda otomatik `v1.2.1` bildirimi belirir; **`Şimdi Güncelle`** butonuna tek tıkla yeni sürüm `SHA-256` bütünlük doğrulamalı olarak indirilir ve uygulama kendi kendini otomatik yeniler.

### SHA-256 Dosya Doğrulama (*File Integrity Checksum — v1.2.1*)

İndirdiğiniz `UltimateMakro.exe` dosyasının değiştirilmemiş orijinal **Elapreid** sürümü (`v1.2.1`) olduğunu doğrulamak için resmi **[SHA256SUMS.txt](SHA256SUMS.txt)** değerini karşılaştırabilirsiniz:

| Dosya | Sürüm | Boyut | Algoritma | Resmi Özüt (*Checksum*) |
| :--- | :--- | :--- | :--- | :--- |
| `UltimateMakro.exe` | `v1.2.1` | `276.9 KB` | **SHA-256** | `59a32e16a19ce809e0aee6952de57ce30161f295961699c50ca091fe1c90e759` |

Windows Komut İstemi (*CMD*) veya PowerShell üzerinden doğrulamak için:
```powershell
certutil -hashfile UltimateMakro.exe SHA256
```

---

## Resmi VirusTotal Güvenlik Raporu ve Şeffaflık Açıklaması (`v1.2.1`)

Her yeni güncellemede olduğu gibi `UltimateMakro.exe` (`v1.2.1`, SHA-256: `59a32e16a19ce809e0aee6952de57ce30161f295961699c50ca091fe1c90e759`) derlemesi canlı olarak **VirusTotal** üzerinde yeniden taranmış ve güncel sonuçlar aşağıda şeffaf biçimde açıklanmıştır:

- **Canlı VirusTotal Raporu (`v1.2.1`):** **[VirusTotal Raporunu Görüntüle (67 / 70 Temiz)](https://www.virustotal.com/gui/file/59a32e16a19ce809e0aee6952de57ce30161f295961699c50ca091fe1c90e759)**
- **Dünyanın Önde Gelen Güvenlik Motorlarının Tamamı Temiz (`Undetected`):**
  - **Microsoft Defender:** `Undetected (Temiz)`
  - **Kaspersky:** `Undetected (Temiz)`
  - **BitDefender:** `Undetected (Temiz)`
  - **ESET-NOD32:** `Undetected (Temiz)`
  - **Avast / AVG:** `Undetected (Temiz)`
  - **Google / CrowdStrike Falcon / Symantec / McAfee:** `Undetected (Temiz)`

### Neden 3 Sezgisel / Yapay Zeka (ML) Motorunda Uyarı Görünüyor? (*v1.2.1 False-Positive Analizi*)

70 güvenlik motorunun **67'si `v1.2.1` dosyasını tamamen temiz (`Undetected`)** onaylarken, bilinen bir zararlı imzası yerine otomatik yapay zeka ve sezgisel davranış tahmini (*Machine Learning / Heuristic*) yürüten **3 yan motor** aşağıdaki teknik nedenlerle yanlış pozitif (*false-positive*) üretmektedir:

| Motor | Görünen Etiket (`v1.2.1`) | Neden Bu Uyarı Çıkıyor? (Teknik Sebep) |
| :--- | :--- | :--- |
| **Malwarebytes** | `MachineLearning/Anomalous.100%` | Gerçek bir virüs imzası değildir; `Anomalous` etiketi, bu yeni `v1.2.1` yürütülebilir dosyasının az önce derlenmiş yeni bir `SHA-256` özetine sahip olduğunu ve henüz geniş kurumsal bulut telemetri geçmişi birikmediğini ifade eder. |
| **VirIT** | `Trojan.Win32.MSIL_Heur.A` | `MSIL_Heur` (*.NET Sezgisel Analiz*), uygulamanın sanal fare/klavye görevlerini yerine getirmek için kullandığı düşük seviyeli Windows API çağrılarını (`SendInput` + donanım `ScanCode`, arka plan pencere mesajlaşması `PostMessage`, fiziksel basılı tutma kancası `WH_MOUSE_LL` ve otomatik güncelleme) bir arada gördüğünde ürettiği genel sezgisel tahmindir. |
| **SecureAge** | `Malicious` | Ücretli kurumsal sertifika otoritesi (*EV Code Signing*) yerine yerel **`CN=Elapreid`** geliştirici imzası (*self-signed*) kullanıldığı için VirusTotal üzerindeki `invalid-signature` etiketine otomatik tepki verir. |

> **Güvenlik Garantisi:** Uygulama hiçbir gizli arka plan servisi kurmaz, hiçbir kişisel veri toplamaz ve pencereyi (`X`) kapattığınız salisede Görev Yöneticisi üzerinden `0` kalıntı işlemle tamamen sonlanır.

---

## `v1.2.1` Yenilikleri ve Öne Çıkan Özellikler

### 1. Sanal Fare & Sanal Klavye Motoru (*Virtual HID & Arka Plan Sanal Pencere*) — YENİ (`v1.2.1`)!
- **`⚡ Sanal HID (Tüm Oyunlar)` Modu:** Donanım tarama kodları (`ScanCode` + `MapVirtualKey`) ve tam sanal masaüstü (`MOUSEEVENTF_VIRTUALDESK`) katmanıyla 3B oyunlarda ve çoklu ekranlarda kayıpsız sanal fare/klavye girişi üretir.
- **`👻 Sanal Arka Plan (Çoklu Ekran / PostMessage)` Modu:** Bir hedef pencere kilitlediğinizde (örn. 1. monitördeki oyun veya uygulama), sanal fare tıklamalarını ve sanal `WASD`/klavye tuşlarını doğrudan hedef pencereye arka plandan iletir; böylece **2. monitörde kendi gerçek farenizi ve klavyenizi özgürce kullanmaya devam edebilirsiniz**.
- **Çoklu Tuş Yuvalarında Sanal Klavye Çıkışı (`⌨`):** **`Çoklu & Sıralı -> ⌨ Çoklu Tuş Makrosu`** sekmesindeki 3 yuvanın her birine artık yalnızca sanal fare (`Sol / Sağ / Orta`) değil, aksiyon butonuna tıklayarak veya sağ tıklayarak istediğiniz herhangi bir **Sanal Klavye tuşunu** (`Space`, `E`, `F`, `R`, `1` vb.) seri makro olarak atayabilirsiniz.

### 2. Çoklu Monitör & `Per-Monitor V2` Yüksek DPI Ölçeklemesi — YENİ (`v1.2.1`)!
- **2K / 4K / Ultrawide & Karışık DPI Tam Uyum:** Resmi `PerMonitorV2` yüksek DPI mimarisi ve `SnapsToDevicePixels` / `ClearType` piksel hizalaması sayesinde `%100`, `%125`, `%150`, `%200+` ölçekli büyük veya farklı çözünürlüklü çoklu monitörlerde bulanıklaşma ve koordinat kayması yaşanmaz.
- **Negatif Koordinatlı Çoklu Ekran Hedefleri:** Sol veya üst tarafta konumlandırılmış ikincil monitörlerde (negatif `X/Y` koordinatları dahil) **`①, ②, ③` Ekran Sıralı Tıklama** halkaları gerçek fiziksel piksel merkezine kilitlenir.
- **Çoklu Monitör OSD Ekran Seçici:** **`⚙ Ayarlar`** içindeki Oyun İçi Canlı İzleme Göstergesi (**OSD**) kartından **`Ekran: Oto / M1 / M2...`** butonuyla göstergenin hangi monitörün hangi köşesinde duracağını seçebilirsiniz.

### 3. Yeni Nesil Premium Tasarım & Ultra Düşük RAM / `%0` Boşta CPU — YENİ (`v1.2.1`)!
- **Premium Obsidian Carbon & Alabaster Pearl Arayüz:** Windows 10/11 yerel **DWM koyu/açık pencere başlığı** ve yuvarlatılmış çerçeve entegrasyonu, özel tasarım modern yuvarlatılmış `Slider` kontrolü ve katmanlı yüzeyler.
- **Sıfır-Tahsisli (*Zero-Allocation*) Hafif Motor:** Ağır GPU `Blur`/`DropShadow` doku tamponları kullanmadan donmuş (*Frozen*) vektör fırçalar, iş parçacığı başına sabit `[ThreadStatic]` giriş tamponu (200 CPS hızında bile `0 byte` bellek tahsisi), kirli-kontrol (*dirty-check*) zamanlayıcısı ile boşta **`%0.0` CPU** ve açılış sonrası otomatik bellek sıkıştırma (`~61 MB` hafif çalışma belleği).

### 4. Ekran Üstü Sıralı Tıklama, Gelişmiş Anti-AFK (`WASD` + Dalgalı Fare) & Kill Switch
- **Ekran Üstü Sıralı Tıklama (`①, ②, ③...`):** Ekrana istediğiniz kadar numaralı hedef yerleştirip sırayla otomatik tıklatın.
- **Gelişmiş Anti-AFK:** Ayarlanabilir saniye aralığı ve basılı kalma süresiyle rastgele `W, A, S, D` hareketi + insan bilek kavisini taklit eden doğal dalgalı sağ/sol fare çevirme + uyku engelleme.
- **Acil Durdurma (`Kill Switch - F12`):** Tek tuşla çalışan tüm makroları, sıralı hedefleri ve `WASD` basışlarını milisaniyede zorunlu durdurur.
- **Hedef Pencere Kilidi, Oyun İçi Canlı OSD, `.umakro` Profil Yönetimi ve `TR | EN | RU` Canlı Dil Desteği.**

---

## English Overview

**Ultimate Makro v1.2.1** (developed by **Elapreid**) is a lightweight, high-precision Windows virtual mouse/keyboard macro, multi-monitor sequence clicker, advanced Anti-AFK suite, in-game live OSD overlay, and CPS tester.
- **New in v1.2.1:** **Virtual Mouse & Virtual Keyboard Engine** (*Virtual HID* + *Multi-Monitor Background Window `PostMessage`* mode + Virtual Keyboard key output in Multi-Key slots), **`Per-Monitor V2` High-DPI & Multi-Monitor Scaling** (zero drift across 2K/4K/Ultrawide & mixed-DPI screens + OSD monitor selector), and **Premium DWM Obsidian/Pearl UI** engineered for ultra-low RAM and `0%` idle CPU.

## Краткое описание (Русский)

**Ultimate Makro v1.2.1** (разработчик: **Elapreid**) — премиальный и лёгкий макрос виртуальной мыши и клавиатуры, автокликер по экранным точкам, продвинутый Анти-AFK, игровой OSD-оверлей и тестер CPS для Windows.
- **Новое в v1.2.1:** **Виртуальная мышь и клавиатура** (режим *Вирт. HID* и *Фоновый виртуальный режим окна* для работы на втором мониторе + виртуальные клавиши в мульти-слотах), **масштабирование `Per-Monitor V2` DPI** для больших 2K/4K и мульти-мониторных систем, а также **премиум-дизайн с нативной рамкой DWM** и минимальным потреблением ОЗУ.

---

## Telif Hakkı ve Lisans (Copyright & Proprietary License)

Bu yazılım **açık kaynak değildir** ve **MIT/GPL gibi kopyalama izni veren lisanslara tabi değildir**.
Tüm telif ve mülkiyet hakları **Elapreid**'e aittir (**All Rights Reserved / Tüm Hakları Saklıdır**).

- İzinsiz kopyalanması, başka sitelerde yeniden paylaşılması, satılması, değiştirilmesi, tersine mühendislik (*reverse engineering*) uygulanması ve **Elapreid** geliştirici damgasının kaldırılması kesinlikle yasaktır.
- Resmi telif ve kullanım koşulları belgesi için: **[LICENSE](LICENSE)**

**Copyright © 2026 [Elapreid](https://github.com/Elapreid). All rights reserved.**
