# Online Okey

Python, PyQt5 ve çok iş parçacıklı (multi-threaded) TCP İstemci–Sunucu mimarisi kullanılarak geliştirilmiş, 4 kişilik gerçek zamanlı masaüstü Okey oyunu.

## Özellikler

- **4 Oyunculu TCP Sunucusu (`server.py`):** Varsayılan olarak `127.0.0.1:5555` üzerinde çalışan, satır sonu (`\n`) ile ayrılmış JSON mesajları kullanan çok iş parçacıklı soket sunucusu. Thread-safe `GameManager` kilitleme mekanizması, 4 kişilik bekleme lobisi, bağlantı kopma (disconnect) yönetimi ve hareketsizlik durumunda otomatik taş çekip atan 60 saniyelik tur zaman aşımı içerir.
- **Eksiksiz Okey Kural Motoru (`game_logic.py`):**
  - Standart 106 taşlık set (4 renk × 1–13 × 2 + 2 sahte okey).
  - Otomatik gösterge ve okey taşı hesaplama (`_compute_okey`).
  - Taş dağıtımı (başlayan oyuncuya 15, diğerlerine 14 taş), ortadan taş çekme ve soldaki oyuncunun attığı taşı alma.
  - Okey ve sahte okey jokerlerini destekleyen, geçerli per ve serileri kontrol eden özyinelemeli (recursive) el doğrulayıcı (`_validate_hand`, `_can_partition`).
- **PyQt5 Masaüstü İstemcisi (`client.py`, `style.qss`):**
  - Giriş ekranı, bekleme lobisi ve 3 rakibi, orta/gösterge/atılan taş destelerini ve oyun içi sohbet panelini gösteren üstten görünümlü yeşil çuha oyun masası.
  - Sürükle-bırak ile taş sıralama ve yer değiştirme destekli 2×11 ahşap ıstaka (`RackSlot`) ve `QPainter` ile özel çizilmiş taşlar (`TileButton`).
- **Çoklu İstemci Test Başlatıcısı (`main.py`):** Hızlı 4 oyunculu yerel testler için tek seferde birden fazla bağımsız istemci penceresi açan pratik arayüz başlatıcısı.

## Teknoloji Yığını

- **Dil:** Python 3.10+ (`dict | None` gibi PEP 604 birleşim türü sözdizimini kullanır)
- **Arayüz (GUI):** PyQt5 (5.15.x) + QSS (`style.qss`)
- **Ağ Programlama:** Python standart kütüphaneleri (`socket`, `threading`, `json`)

## Proje Yapısı

```text
Online-Okey/
├── server.py             # Çok iş parçacıklı TCP sunucusu ve tur zaman aşımı izleyici
├── client.py             # PyQt5 istemci arayüzü ve NetworkThread
├── game_logic.py         # 106 taşlık Okey motoru ve özyinelemeli el doğrulayıcı
├── protocol.py           # Satır sonu ayrımlı JSON mesaj oluşturucu/ayrıştırıcıları
├── config.py             # Ağ, oyun kuralları, zaman aşımı ve arayüz sabitleri
├── main.py               # Yerel çoklu istemci test başlatıcısı
├── style.qss             # Qt stil dosyası
└── KURULUM_REHBERI.txt   # Detaylı Türkçe kurulum ve LAN/VPN rehberi
```

## Ekip ve Detaylı Görev Dağılımı

Proje, 4 kişilik ekip çalışmasıyla aşağıdaki modüllere ve sorumluluk alanlarına ayrılarak geliştirilmiştir:

| Ekip Üyesi | Ana Rol | Sorumlu Olduğu Dosyalar | Temel Katkı Alanı |
| :--- | :--- | :--- | :--- |
| **Mümün Can Yıldız** | Arayüz (GUI), Tasarım & UX Lideri | `client.py`, `style.qss` | PyQt5 masaüstü arayüzü, sürükle-bırak ıstaka ve QSS tema tasarımı |
| **Kerem Günlüoğlu** | Ağ Mimarisi & Sunucu Geliştirici | `server.py`, `protocol.py` | Multi-threaded TCP soket sunucusu, lobi ve JSON iletişim protokolü |
| **Kaan Coşkun** | Oyun Motoru & Algoritma Geliştirici | `game_logic.py` | 106 taşlık Okey kural motoru ve özyinelemeli el doğrulama algoritması |
| **Erhan Öztürk** | Yapılandırma, Test & Dokümantasyon | `main.py`, `config.py`, `KURULUM_REHBERI.txt` | Çoklu istemci test başlatıcısı, sabitler ve LAN/VPN kurulum rehberi |

### 1. Mümün Can Yıldız — Arayüz (GUI), Tasarım & Kullanıcı Deneyimi
- **Sorumlu Olduğu Dosyalar:** `client.py`, `style.qss`
- **Alt Görevler:**
  - Giriş ekranı, 4 kişilik bekleme lobisi ve üstten görünümlü yeşil çuha oyun masası tasarımının kodlanması.
  - 2×11 ahşap ıstaka (`RackSlot`) bileşeni ve sürükle-bırak (drag-and-drop) ile taş sıralama/yer değiştirme mekanizmasının geliştirilmesi.
  - `QPainter` kullanılarak taşların (sayı, renk, sahte okey ve gösterge görselleri) özel olarak çizilmesi (`TileButton`).
  - İstemci tarafında sunucu mesajlarını arayüzü dondurmadan dinleyen `NetworkThread` yapısının bağlanması.
  - Oyun içi sohbet paneli, rakip bilgi alanları, orta/gösterge/atılan taş destelerinin yerleşimi ve `style.qss` ile koyu/modern tema uygulamasının tamamlanması.

### 2. Kerem Günlüoğlu — Ağ Mimarisi & Çok İş Parçacıklı Sunucu
- **Sorumlu Olduğu Dosyalar:** `server.py`, `protocol.py`
- **Alt Görevler:**
  - Varsayılan olarak `127.0.0.1:5555` portunda çalışan, her oyuncuyu ayrı bir thread'de yöneten TCP soket sunucusunun kurulması.
  - Yarış durumlarını (race condition) önlemek için `GameManager` üzerinde thread-safe kilitleme (`lock`) mekanizmasının uygulanması.
  - Satır sonu (`\n`) ile ayrılmış JSON tabanlı istemci–sunucu mesaj protokolünün (`protocol.py`) tanımlanması ve ayrıştırılması.
  - 4 kişilik bekleme lobisi senkronizasyonu, oyuncular arası sıra/durum yayınları (broadcast) ve bağlantı kopma (disconnect) senaryolarının yönetimi.
  - Hareketsiz kalan oyuncular için 60 saniyelik tur zaman aşımı izleyici (timeout monitor) mekanizmasının ve otomatik taş çekme/atma akışının eklenmesi.

### 3. Kaan Coşkun — Oyun Motoru & Kural Doğrulama
- **Sorumlu Olduğu Dosyalar:** `game_logic.py`
- **Alt Görevler:**
  - Standart 106 taşlık destenin (4 renk × 1–13 × 2 + 2 sahte okey) oluşturulması ve rastgele karıştırılması.
  - Gösterge taşının seçilmesi ve bu taşa göre okey jokerinin otomatik hesaplanması (`_compute_okey`).
  - Başlayan oyuncuya 15, diğer 3 oyuncuya 14 taş dağıtılması; ortadan taş çekme ve soldaki oyuncunun attığı taşı alma kurallarının uygulanması.
  - Okey ve sahte okey jokerlerini de hesaba katarak geçerli per ve serileri kontrol eden özyinelemeli (recursive) el doğrulama algoritmasının (`_validate_hand`, `_can_partition`) yazılması.
  - Kazanma, geçersiz el/per hataları ve uç durum (edge-case) testlerinin doğrulanması.

### 4. Erhan Öztürk — Yapılandırma, Test Aracı & Dokümantasyon
- **Sorumlu Olduğu Dosyalar:** `main.py`, `config.py`, `KURULUM_REHBERI.txt`
- **Alt Görevler:**
  - Hızlı 4 oyunculu yerel testler için tek tıkla birden fazla bağımsız istemci penceresi açan `main.py` test başlatıcısı arayüzünün geliştirilmesi.
  - Ağ ayarları (`HOST`, `PORT`), tur süresi (60 sn), taş/renk tanımları ve arayüz sabitlerinin tek merkezde (`config.py`) toplanması.
  - Oyun içi sohbet, lobiye giriş-çıkış, zaman aşımı ve 4 oyunculu senkronizasyon testlerinin uçtan uca yürütülmesi.
  - Yerel ağ (LAN) ve sanal ağ (Radmin VPN / Hamachi) üzerinden çoklu bilgisayar bağlantısı için adım adım Türkçe `KURULUM_REHBERI.txt` belgesinin hazırlanması.

## Başlangıç

### Gereksinimler

- Python 3.10+
- PyQt5

### Kurulum

```bash
git clone https://github.com/yildizmumuncan-rgb/Online-Okey.git
cd Online-Okey
pip install PyQt5
```

### Yerel Olarak Çalıştırma

1. Sunucuyu başlatın:
   ```bash
   python server.py
   ```
2. 4 istemciyi başlatın (4 ayrı terminalde `python client.py` çalıştırarak veya test başlatıcısı ile):
   ```bash
   python main.py
   ```
3. 4 istemci penceresi açmak için **"YENİ OYUNCU EKLE"** butonuna 4 kez tıklayın.
4. `127.0.0.1` adresi ve `5555` portu üzerinden bağlanın (4 oyuncu da katıldığında oyun otomatik olarak başlar).

## LAN / VPN Üzerinden Oynama

Yerel ağ (LAN) veya sanal yerel ağ (ör. Radmin VPN, Hamachi) üzerindeki diğer bilgisayarlardan bağlantı kabul etmek için `config.py` dosyasındaki `HOST` değerini güncelleyin (ör. `0.0.0.0`) ve diğer oyuncuların giriş ekranına sunucuyu kuran kişinin IP adresini girmesini sağlayın. Adım adım Türkçe anlatım için `KURULUM_REHBERI.txt` dosyasına göz atabilirsiniz.
