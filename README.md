# Azərbaycanda Nağdsız Ödənişlərin İnkişafı: Zaman Üzrə Dinamika və Regionlararası Fərqlər

Bu Power BI layihəsi 2018–2026-cı illər ərzində Azərbaycanda nağdsız ödənişlərin dinamikasını, nağd və nağdsız əməliyyatların həcm müqayisəsini, ödəniş kanallarını və iqtisadi rayonlar üzrə infrastrukturun (ATM, POS, özünəxidmət) paylanmasını təhlil edir.

## 📊 Əsas Göstəricilər (KPI)

| Göstərici | Dəyər |
| :--- | :--- |
| **Nağdsız ödənişlərin payı (%)** | 42.85% |
| **Nağdsız ödənişlərin həcmi (mln. AZN)** | 357.71K |
| **Nağd ödənişlərin həcmi (mln. AZN)** | 275.64K |
| **Ümumi əməliyyat sayı (min)** | 9.42M |
| **Elektron ticarət əməliyyatlarının həcmi** | 297.34K |
| **Nağdsız POS ödənişlərinin həcmi** | 59.67K |

## 📈 Dashboard Bölmələri və Vizualizasiyalar

### 1. Ümumi Baxış və Zaman Üzrə Dinamika
* **Aylıq/illik dinamika:** 2018-ci ildən 2026-cı ilə qədər nağdsız ödənişlərin payı ~18%-dən ~70%-ə yaxın səviyyəyə yüksəlib.

Ümumi Baxış və Dinamika
<img width="1328" height="805" alt="overview" src="https://github.com/user-attachments/assets/85924b2c-b530-4f4c-b919-ec810a8cfba6" />

### 2. İllik Müqayisə və Regionlararası İnfrastruktur
* **İllər üzrə müqayisə:** 2023-cü ildən etibarən nağdsız ödənişlərin həcmi nağd ödənişləri üstələyir.
* **Regional paylanma:** Ödəniş infrastrukturu (bankomat, ümumi və təmassız POS, özünəxidmət terminalları) əsasən Bakı şəhərində cəmlənib, ardınca Abşeron–Xızı və Gəncə–Daşkəsən iqtisadi rayonları gəlir.
* **İnteraktiv filtr:** İqtisadi rayonlar üzrə dinamik filtrləmə imkanı mövcuddur.

Regionlararası Müqayisə
<img width="1337" height="810" alt="regions" src="https://github.com/user-attachments/assets/56f9f213-528b-4f75-b91c-15e8ed9c5ca8" />

### 3. Ödəniş Kanalları üzrə Təhlil
* **Kanalların dinamikası:** Elektron ticarət əməliyyatları rəqəmsal ödənişlərin əsas drayveri kimi kəskin artım nümayiş etdirir; digər kanallara POS, özünəxidmət və nağdsız ATM əməliyyatları daxildir.
* **Ümumi pay bölgüsü:** Ümumi ödəniş həcmində nağdsız ödənişlər 56.48%, nağd ödənişlər isə 43.52% təşkil edir (illər üzrə filtrləmə mövcuddur).

Ödəniş Kanalları
<img width="1338" height="807" alt="channels" src="https://github.com/user-attachments/assets/6bac693e-c629-41f1-b9ab-6d2a3558ced3" />

## 📁 Layihənin Strukturu

```text
├── data/                  # İlkin məlumat faylları (CSV / Excel / DB)
├── dashboard/             # Power BI (.pbix) faylı
├── screenshots/           # Dashboard ekran görüntüləri (overview.png, regions.png, channels.png)
└── README.md              # Layihə sənədləşdirməsi

```
---

## 💡 Xülasə
2018–2026-cı illər ərzində Azərbaycanda nağdsız ödənişlər sürətlə genişlənərək 2023-cü ildən etibarən həcm baxımından nağd ödənişləri üstələyib və əsasən elektron ticarət hesabına böyüyüb. Bununla belə, ödəniş infrastrukturu və POS terminallar hələ də əsasən Bakı və bir neçə aparıcı iqtisadi rayonda cəmlənib.
