# Ultimate Makro

![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6?style=flat-square)
![Version](https://img.shields.io/badge/S%C3%BCr%C3%BCm-v1.2.2-10B981?style=flat-square)
![DPI](https://img.shields.io/badge/DPI-Per--Monitor%20V2%20(2K%2F4K%20Multi--Mon)-38BDF8?style=flat-square)
![Languages](https://img.shields.io/badge/Dil-TR%20%7C%20EN%20%7C%20RU-F59E0B?style=flat-square)
![Developer](https://img.shields.io/badge/Geli%C5%9Ftirici-Elapreid-18181B?style=flat-square)
![SHA256](https://img.shields.io/badge/B%C3%BCt%C3%BCnl%C3%BCk-SHA--256%20Verified-0284C7?style=flat-square)
[![VirusTotal](https://img.shields.io/badge/VirusTotal-67%2F70%20Temiz%20(Raporu%20G%C3%B6r)-10B981?style=flat-square)](https://www.virustotal.com/gui/file/a7b16dabd29386b3907d0ff91c1d37fb5d64d0037028e0c8b93e6dcf027e0488)
![License](https://img.shields.io/badge/Telif-All%20Rights%20Reserved%20(%C2%A9%202026--2027%20Elapreid)-DC2626?style=flat-square)

**Ultimate Makro**, **Elapreid** tarafından geliştirilmiş; **Sesli Başlangıç/Durdurma Uyarısı (`🔊`)**, **Sınırsız Kayıtlı İsimli Oyun Profilleri** (*hazır Valorant, CS2, Minecraft, Anti-AFK profilleri + sınırsız özel isimli profil oluşturma*), **Sanal Fare & Sanal Klavye** motoru (*Sanal HID* + çoklu ekranlar için *Arka Plan Sanal Pencere* modu), **Çoklu Monitör & `Per-Monitor V2` Yüksek DPI** (2K / 4K / Ultrawide) ölçeklemesi, fiziksel basılı tutma modu, ekran üstü sürüklenebilir numaralı hedeflerle sıralı tıklama, çoklu tuş makro yuvaları, rastgele `WASD` ve doğal dalgalı fare çevirmeli gelişmiş **Anti-AFK** sistemi, acil durdurma tuşu (**Kill Switch**), oyun içi canlı izleme göstergesi (**OSD**) ve tek tıkla otomatik güncelleme sunan düşük RAM tüketimli premium bir Windows otomasyon uygulamasıdır.

---

## İndirme, Kurulum ve Otomatik Güncelleme

1. Sağ taraftaki **[Releases](https://github.com/Elapreid/Ultimate-Makro/releases)** bölümünden en güncel **`UltimateMakro.exe`** (`v1.2.2`) dosyasını indirin.
2. Kurulum gerektirmez (*Portable* — `~303 KB`); doğrudan çift tıklayarak çalıştırabilirsiniz.
3. İlk açılışta Windows SmartScreen bilgi ekranı görünürse **"Ek bilgi" (*More info*) -> "Yine de çalıştır" (*Run anyway*)** seçeneğine tıklamanız yeterlidir.
4. **Tek Tıkla Otomatik Güncelleme:** Önceki bir sürümü (`v1.2.0` / `v1.2.1`) kullanan kişiler uygulamayı açtığında üst barda otomatik `v1.2.2` bildirimi belirir; **`Şimdi Güncelle`** butonuna tek tıkla yeni sürüm `SHA-256` bütünlük doğrulamalı olarak indirilir ve uygulama kendi kendini otomatik yeniler.

### SHA-256 Dosya Doğrulama (*File Integrity Checksum — v1.2.2*)

İndirdiğiniz `UltimateMakro.exe` dosyasının değiştirilmemiş orijinal **Elapreid** sürümü (`v1.2.2`) olduğunu doğrulamak için resmi **[SHA256SUMS.txt](SHA256SUMS.txt)** değerini karşılaştırabilirsiniz:

| Dosya | Sürüm | Boyut | Algoritma | Resmi Özüt (*Checksum*) |
| :--- | :--- | :--- | :--- | :--- |
| `UltimateMakro.exe` | `v1.2.2` | `303.4 KB` | **SHA-256** | `a7b16dabd29386b3907d0ff91c1d37fb5d64d0037028e0c8b93e6dcf027e0488` |

Windows Komut İstemi (*CMD*) veya PowerShell üzerinden doğrulamak için:
```powershell
certutil -hashfile UltimateMakro.exe SHA256
```

---

## Resmi VirusTotal Güvenlik Raporu ve Şeffaflık Açıklaması (`v1.2.2`)

Her yeni sürümde olduğu gibi `UltimateMakro.exe` (`v1.2.2`, SHA-256: `a7b16dabd29386b3907d0ff91c1d37fb5d64d0037028e0c8b93e6dcf027e0488`) derlemesi canlı olarak **VirusTotal** üzerinde taranmış ve güncel sonuçlar aşağıda şeffaf biçimde açıklanmıştır:

- **Canlı VirusTotal Raporu (`v1.2.2`):** **[VirusTotal Raporunu Görüntüle (67 / 70 Temiz)](https://www.virustotal.com/gui/file/a7b16dabd29386b3907d0ff91c1d37fb5d64d0037028e0c8b93e6dcf027e0488)**
- **Dünyanın Önde Gelen Güvenlik Motorlarının Tamamı Temiz (`Undetected`):**
  - **Microsoft Defender:** `Undetected (Temiz)`
  - **Kaspersky:** `Undetected (Temiz)`
  - **BitDefender:** `Undetected (Temiz)`
  - **ESET-NOD32:** `Undetected (Temiz)`
  - **Avast / AVG:** `Undetected (Temiz)`
  - **Google / CrowdStrike Falcon / Symantec / McAfee:** `Undetected (Temiz)`

### Neden 3 Sezgisel / Yapay Zeka (ML) Motorunda Uyarı Görünüyor? (*v1.2.2 False-Positive Analizi*)

70 güvenlik motorunun **67'si `v1.2.2` derlemesini tamamen temiz (`Undetected`)** onaylarken, bilinen bir virüs imzası yerine otomatik yapay zeka ve sezgisel davranış tahmini (*Machine Learning / Heuristic*) kullanan **3 yan motor** aşağıdaki teknik nedenlerle yanlış pozitif (*false-positive*) üretmektedir:

| Motor | Görünen Etiket (`v1.2.2`) | Neden Bu Uyarı Çıkıyor? (Teknik Sebep) |
| :--- | :--- | :--- |
| **Malwarebytes** | `MachineLearning/Anomalous.100%` | Gerçek bir zararlı yazılım imzası değildir; `Anomalous` etiketi, bu yeni `v1.2.2` yürütülebilir dosyasının az önce derlenmiş yeni bir `SHA-256` özetine sahip olduğunu ve henüz geniş kurumsal kullanıcı geçmişi birikmediğini ifade eder. |
| **VirIT** | `Trojan.Win32.MSIL_Heur.A` | `MSIL_Heur` (*.NET Sezgisel Analiz*), uygulamanın makro ve sanal giriş görevlerini yerine getirmek için kullandığı düşük seviyeli Windows API çağrılarını (`SendInput` + `ScanCode`, `PostMessage`, fiziksel basılı tutma kancası `WH_MOUSE_LL` ve otomatik güncelleme) bir arada gördüğünde ürettiği genel sezgisel tahmindir. |
| **SecureAge** | `Malicious` | Ücretli kurumsal sertifika otoritesi (*EV Code Signing*) yerine yerel **`CN=Elapreid`** geliştirici imzası (*self-signed*) kullanıldığı için VirusTotal üzerindeki `invalid-signature` etiketine otomatik tepki verir. |

> **Güvenlik Garantisi:** Uygulama hiçbir gizli arka plan servisi kurmaz, hiçbir kişisel veri toplamaz ve pencereyi (`X`) kapattığınız salisede Görev Yöneticisi üzerinden `0` kalıntı işlemle tamamen sonlanır.

---

## `v1.2.2` Yenilikleri ve Öne Çıkan Özellikler

### 1. Sınırsız Kayıtlı İsimli Profiller (*Hazır Valorant, CS2, Minecraft, Anti-AFK + Özel Profiller*) — YENİ (`v1.2.2`)!
- **Hazır Oyun Profilleriyle Başlar:** İlk açılışta **`Profil 1 — Valorant`**, **`Profil 2 — CS2`**, **`Profil 3 — Minecraft`** ve **`Profil 4 — Anti-AFK`** profilleri hazır ayarlanmış olarak gelir; sekme çubuğunun hemen altındaki **`📁 Profil`** menüsünden oyunlar arasında tek tıkla geçiş yapabilirsiniz.
- **Sınırsız Profil Oluşturma & Özel İsimlendirme:** **`＋ Yeni`** butonuna tıklayarak hiçbir sınır olmadan istediğiniz kadar yeni profil açabilir, her birine dilediğiniz özel ismi koyabilir (*örn. `Valo Vandal`, `CS2 Tec-9`, `Rust`, `MMO Farm`*), **`✎`** ile adını değiştirebilir, **`💾 Kaydet`** ile güncelleyebilir veya **`🗑`** ile silebilirsiniz.
- **`.umakro` Dosya Aktarımı:** İçe aktardığınız harici `.umakro` dosyaları da otomatik olarak kendi ismiyle kayıtlı profil listenize eklenir.

### 2. Sesli Başlangıç & Durdurma Uyarısı (`🔊` / `🔇`) — YENİ (`v1.2.2`)!
- **Anlık Akustik Geri Bildirim:** Oyun içindeyken ekrana bakmanıza gerek kalmadan makronun **başladığını** (yükselen kristal çift ton), **durduğunu** (alçalan yumuşak çift ton) veya **Acil Durdurma (`Kill Switch`)** tuşunun devreye girdiğini anında sesli olarak duyarsınız.
- **Sıfır Gecikme & Tek Tıkla Kontrol:** Harici ses dosyası gerektirmez; bellekte sentezlenen hafif PCM ses motoru sayesinde tıklama döngüsünü milisaniye bile yavaşlatmaz. Üst bardaki **`🔊` / `🔇`** butonundan veya **`⚙ Ayarlar`** sekmesinden tek tıkla açıp kapatabilir, **`🔊 Sesi Dene`** ile test edebilirsiniz.

### 3. Sanal Fare & Sanal Klavye Motoru (*Virtual HID & Arka Plan Sanal Pencere*)
- **`⚡ Sanal HID (Tüm Oyunlar)` & `👻 Sanal Arka Plan (Çoklu Ekran / PostMessage)`:** Hedef pencere kilitlendiğinde 1. monitördeki oyuna arka plandan sanal tıklama ve sanal klavye gönderirken, 2. monitörde gerçek farenizi özgürce kullanabilirsiniz.
- **Çoklu Tuş Yuvalarında Sanal Klavye (`⌨`):** `#1, #2, #3` yuvalarına sanal fare (`Sol / Sağ / Orta`) veya istediğiniz herhangi bir **Sanal Klavye tuşunu** (`Space`, `E`, `F`, `R` vb.) atayın.

### 4. Çoklu Monitör `Per-Monitor V2` DPI, Anti-AFK (`WASD` + Dalgalı Fare), OSD & Düşük RAM
- **2K / 4K / Ultrawide Çoklu Monitör DPI Uyumu:** Karışık DPI ölçekli çoklu ekranlarda sıfır koordinat kaymasıyla çalışan `①, ②, ③` sıralı tıklama halkaları ve monitör seçilebilir (`Oto / M1 / M2...`) oyun içi **OSD** göstergesi.
- **Gelişmiş Anti-AFK & İnsansı Tıklama:** Ayarlanabilir rastgele `WASD` hareketi, robotik olmayan doğal dalgalı sağ/sol fare çevirme ve çan eğrisi (*Gaussian*) insansı tıklama.
- **Premium DWM Arayüz & Düşük RAM (`~63 MB`, Boşta `%0.0` CPU).**

---

## English Overview

**Ultimate Makro v1.2.2** (developed by **Elapreid**, © 2026–2027) is a lightweight, high-precision Windows virtual mouse/keyboard macro, unlimited profile manager, multi-monitor sequence clicker, advanced Anti-AFK suite, in-game live OSD overlay, and CPS tester.
- **New in v1.2.2:** **Audio Start/Stop/Kill-Switch Chimes (`🔊`)**, **Unlimited Built-in Named Profiles** (comes pre-loaded with *Valorant*, *CS2*, *Minecraft*, and *Anti-AFK* profiles + unlimited custom named profiles), and updated **2026–2027 Proprietary License**.

## Краткое описание (Русский)

**Ultimate Makro v1.2.2** (разработчик: **Elapreid**, © 2026–2027) — премиальный и лёгкий макрос виртуальной мыши и клавиатуры, менеджер безлимитных профилей, автокликер по экранным точкам, Анти-AFK, игровой OSD-оверлей и тестер CPS для Windows.
- **Новое в v1.2.2:** **Звуковые оповещения запуска и остановки (`🔊`)**, **безлимитные именованные профили** (готовые профили *Valorant*, *CS2*, *Minecraft*, *Анти-AFK* + создание своих профилей без ограничений) и обновлённая лицензия **© 2026–2027 Elapreid**.

---

## Telif Hakkı ve Lisans (Copyright & Proprietary License — 2026–2027)

Bu yazılım **açık kaynak değildir** ve **MIT/GPL gibi kopyalama izni veren lisanslara tabi değildir**.
Tüm telif ve mülkiyet hakları **Elapreid**'e aittir (**All Rights Reserved / Tüm Hakları Saklıdır**).

- İzinsiz kopyalanması, başka sitelerde yeniden paylaşılması, satılması, değiştirilmesi, tersine mühendislik (*reverse engineering*) uygulanması ve **Elapreid** geliştirici damgasının kaldırılması kesinlikle yasaktır.
- Resmi 2026–2027 telif ve kullanım koşulları belgesi için: **[LICENSE](LICENSE)**

**Copyright © 2026-2027 [Elapreid](https://github.com/Elapreid). All rights reserved.**
