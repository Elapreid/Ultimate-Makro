# Ultimate Makro

![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6?style=flat-square)
![Version](https://img.shields.io/badge/S%C3%BCr%C3%BCm-v1.0.2-10B981?style=flat-square)
![Languages](https://img.shields.io/badge/Dil-TR%20%7C%20EN%20%7C%20RU-F59E0B?style=flat-square)
![Developer](https://img.shields.io/badge/Geli%C5%9Ftirici-Elapreid-18181B?style=flat-square)
![SHA256](https://img.shields.io/badge/B%C3%BCt%C3%BCnl%C3%BCk-SHA--256%20Verified-0284C7?style=flat-square)
[![VirusTotal](https://img.shields.io/badge/VirusTotal-67%2F70%20Temiz%20(Raporu%20G%C3%B6r)-10B981?style=flat-square)](https://www.virustotal.com/gui/file/7be7e700275a3683caf93b28adf23b732d14ca755aaf3220745182e8fe22a685)
![License](https://img.shields.io/badge/Telif-All%20Rights%20Reserved%20(%C2%A9%20Elapreid)-DC2626?style=flat-square)

**Ultimate Makro**, **Elapreid** tarafından geliştirilmiş; düşük gecikmeli fiziksel basılı tutma modu, milisaniye (`MS`) ve `CPS` hız kontrolü, AFK kesintisiz devam özelliği, insansı tıklama motoru ve canlı CPS test alanı sunan modern bir Windows fare makrosu uygulamasıdır.

---

## İndirme ve Kurulum

1. Sağ taraftaki **[Releases](https://github.com/Elapreid/Ultimate-Makro/releases)** bölümünden en güncel **`UltimateMakro.exe`** dosyasını indirin.
2. Kurulum gerektirmez (*Portable*); doğrudan çift tıklayarak çalıştırabilirsiniz.
3. İlk açılışta Windows SmartScreen bilgi ekranı görünürse **"Ek bilgi" (*More info*) -> "Yine de çalıştır" (*Run anyway*)** seçeneğine tıklamanız yeterlidir.

### SHA-256 Dosya Doğrulama (*File Integrity Checksum*)

İndirdiğiniz `UltimateMakro.exe` dosyasının değiştirilmemiş orijinal **Elapreid** sürümü (`v1.0.2`) olduğunu doğrulamak için resmi **[SHA256SUMS.txt](SHA256SUMS.txt)** değerini karşılaştırabilirsiniz:

| Dosya | Algoritma | Resmi Özüt (*Checksum*) |
| :--- | :--- | :--- |
| `UltimateMakro.exe` | **SHA-256** | `7be7e700275a3683caf93b28adf23b732d14ca755aaf3220745182e8fe22a685` |

Windows Komut İstemi (*CMD*) veya PowerShell üzerinden doğrulamak için:
```powershell
certutil -hashfile UltimateMakro.exe SHA256
```

---

## Resmi VirusTotal Güvenlik Raporu ve Şeffaflık Açıklaması

Kullanıcı güveni için `UltimateMakro.exe` (`v1.0.2`) dosyasının canlı **VirusTotal** tarama sonucu şeffaf olarak aşağıda paylaşılmıştır:

- **Canlı VirusTotal Raporu:** **[VirusTotal Raporunu Görüntüle (67 / 70 Temiz)](https://www.virustotal.com/gui/file/7be7e700275a3683caf93b28adf23b732d14ca755aaf3220745182e8fe22a685)**
- **Büyük Güvenlik Motorlarının Durumu (%100 Temiz / Undetected):**
  - **Microsoft Defender:** `Undetected (Temiz)`
  - **Kaspersky:** `Undetected (Temiz)`
  - **BitDefender:** `Undetected (Temiz)`
  - **ESET-NOD32:** `Undetected (Temiz)`
  - **Avast / AVG / Avira:** `Undetected (Temiz)`
  - **Google / CrowdStrike Falcon / SentinelOne / McAfee / Symantec / Sophos / TrendMicro / Fortinet:** `Undetected (Temiz)`

### Neden 3 Yapay Zeka (ML) Motorunda Sezgisel Uyarı Görünüyor? (*False-Positive Analizi*)

70 güvenlik motorunun **67'si dosyayı tamamen temiz** onaylarken, imza veritabanı yerine tahmini yapay zeka (*Machine Learning / Heuristic*) kullanan **3 yan motor** aşağıdaki teknik nedenlerle otomatik yanlış pozitif (*false-positive*) üretmektedir:

| Motor | Görünen Etiket | Neden Bu Uyarı Çıkıyor? (Teknik Sebep) |
| :--- | :--- | :--- |
| **Malwarebytes** | `MachineLearning/Anomalous.100%` | Gerçek bir virüs tespiti değildir; `Anomalous` etiketi, dosyanın yeni derlenmiş ve Malwarebytes'ın ticari yazılım veritabanında henüz tanınmayan yeni bir `.exe` olduğunu belirtir. |
| **Tamiza** | `ML:MSIL/Generic.T5` | `ML:MSIL/Generic` (*Machine Learning .NET Generic*), uygulamanın bir fare makrosu olarak doğası gereği Windows tıklama (`SendInput`), fiziksel basılı tutma algılama (`WH_MOUSE_LL`) ve isteğe bağlı *"Windows Başlangıcında Çalıştır"* kayıt defteri özelliklerini bir arada barındırmasından kaynaklanır. |
| **SecureAge** | `Malicious` | Ücretli kurumsal sertifika otoritesi (*DigiCert / Sectigo*) yerine bireysel geliştirici sertifikası (`CN=Elapreid`, *self-signed*) kullanıldığı için VirusTotal üzerindeki `invalid-signature` etiketine otomatik tepki verir. |

> **Özet:** Uygulama içerisinde hiçbir zararlı kod veya gizli arka plan servisi bulunmamaktadır; pencereyi (`X`) kapattığınız anda Görev Yöneticisi üzerinden tamamen sonlanır.

---

## Öne Çıkan Özellikler

### 1. Fiziksel Basılı Tutma & Otomatik Modlar
- **Fareye Basılı Tut (`Hold Mouse`):** `F6` (veya atadığınız kısayol) ile modu hazır hale getirdiğinizde, seçtiğiniz fare tuşuna (**Sol**, **Sağ**, **Orta** veya **Sol+Sağ**) basılı tuttuğunuz sürece seri tıklar; parmağınızı çektiğiniz anda milisaniye gecikmeden durur.
- **Sürekli Otomatik (`Auto Toggle`):** Kısayola bir kez bastığınızda el değmeden sürekli otomatik tıklar, tekrar bastığınızda durur.
- **Kısayol Basılı Tut (`Hold Hotkey`):** Klavyeden bir tuşa veya farenin yan tuşlarına (**Mouse 4 / Mouse 5**) basılı tuttuğunuz sürece tıklar.

### 2. Hem CPS Hem Milisaniye (`MS`) Hız Kontrolü
- **CPS Modu (`1 – 200 CPS`):** Saniyedeki tıklama sayısını kaydırıcı, hızlı seçim butonları (`10 / 15 / 25 / 50 / 100`) veya sayı kutusuyla belirleyin.
- **MS Aralığı Modu (`5 ms – 60.000 ms`):** Kaç milisaniyede bir tıklama yapılacağını (örneğin her `50 ms`, `500 ms` veya `2500 ms`'de bir tık) tam milisaniye hassasiyetiyle ayarlayın.

### 3. AFK Kesintisiz Devam Modu
- Bilgisayar başından ayrıldığınızda (**AFK**) makronun el değmeden kesintisiz çalışmaya devam etmesini sağlar.
- **Uyku & Ekran Kilidi Önleyici:** AFK süresince bilgisayarın uykuya geçmesini veya ekranın kapanmasını engeller.
- **Anti-AFK Mikro Fare Kıpırdatma:** Oyunların hareketsizlikten (*idle kick*) atmasını önlemek için hedefi bozmadan periyodik mikro hareket uygular.
- **Süre Sınırı & Canlı Sayaç:** `∞` (Süresiz), `15m`, `30m`, `1h`, `2h` otomatik durdurma seçenekleri ve canlı `AFK: 00:00:00` sayacı.

### 4. Gelişmiş İnsansı Tıklama (*Humanizer*)
- Sabit robotik aralıklar yerine **çan eğrisi (*Gaussian*)** dağılımıyla gerçek insan elini taklit eder (`Hafif ±10%`, `Doğal ±20%`, `Yoğun ±35%`).
- **Gerçekçi Parmak Basışı & Ritim Dalgası:** Tuşa basılı kalma süresini ve el ritmini dinamik olarak değiştirir.

### 5. Ayrı CPS Testi Bölmesi & Sade Tasarım
- **Ayrı `CPS Testi` Sekmesi:** Hem kendi el hızınızı hem de makronun gerçek CPS değerini test edebileceğiniz özel tıklama alanı, **Anlık CPS**, **Rekor CPS** ve **Toplam Tık** kartları.
- **Siyah & Beyaz Tema:** Tek tıkla **Siyah** ve **Beyaz** tema geçişi.
- **Çoklu Dil (`TR` | `EN` | `RU`):** Uygulama içinden anında **Türkçe**, **İngilizce** ve **Rusça** dil değişimi.
- **Sistem Ayarları (`⚙`):** İsteğe bağlı **Windows başlangıcında otomatik çalıştırma** ve kapatıldığında (`X`) **Görev Yöneticisi'nden anında tam kapanış** (veya seçime bağlı sistem tepsisinde arka planda çalışma) desteği.
- **Güncelleme Bildirimi:** Yeni bir sürüm yayınlandığında üst barda otomatik bildirim gösterir.

---

## English Overview

**Ultimate Makro** (developed by **Elapreid**) is a lightweight, portable Windows mouse macro, AFK assistant, and live CPS tester.
- **Modes:** Physical Hold-to-Click, Continuous Auto-Toggle, Hold-Hotkey, and hands-free **AFK Mode** (with PC sleep prevention & anti-idle micro-wiggle).
- **Speed Control:** Switch seamlessly between **CPS** (`1–200 CPS`) and exact **Milliseconds** (`5–60,000 ms`).
- **Humanizer:** Gaussian timing spread, realistic finger hold duration, and natural rhythm wave.
- **UI:** Compact non-fullscreen framed window, Black/White themes, dedicated CPS Test tab, update notifier, and instant **TR / EN / RU** languages.

## Краткое описание (Русский)

**Ultimate Makro** (разработчик: **Elapreid**) — компактный макрос для мыши, AFK-помощник и тестер CPS для Windows.
- **Режимы:** Клики при удержании кнопки мыши, постоянный авто-клик, удержание клавиши и **режим AFK** (защита от сна ПК и анти-AFK микро-движение).
- **Скорость и Живой клик:** Настройка в **CPS** или **миллисекундах (МС)**, имитация живой руки, Тёмная/Светлая тема, вкладка **Тест CPS** и языки **TR / EN / RU**.

---

## Telif Hakkı ve Lisans (Copyright & Proprietary License)

Bu yazılım **açık kaynak değildir** ve **MIT/GPL gibi kopyalama izni veren lisanslara tabi değildir**.
Tüm telif ve mülkiyet hakları **Elapreid**'e aittir (**All Rights Reserved / Tüm Hakları Saklıdır**).

- İzinsiz kopyalanması, başka sitelerde yeniden paylaşılması, satılması, değiştirilmesi, tersine mühendislik (*reverse engineering*) uygulanması ve **Elapreid** geliştirici damgasının kaldırılması kesinlikle yasaktır.
- Resmi telif ve kullanım koşulları belgesi için: **[LICENSE](LICENSE)**

**Copyright © 2026 [Elapreid](https://github.com/Elapreid). All rights reserved.**
