# Azərbaycanda Nağdsız Ödənişlərin İnkişafı: Zaman Üzrə Dinamika və Regionlararası Fərqlər

Bu Power BI layihəsi 2018–2026-cı illər ərzində Azərbaycanda nağdsız ödənişlərin dinamikasını, nağd və nağdsız əməliyyatların həcm müqayisəsini, ödəniş kanallarını və iqtisadi rayonlar üzrə infrastrukturun (ATM, POS, özünəxidmət) paylanmasını təhlil edir[cite: 1, 2, 3].

## 📊 Əsas Göstəricilər (KPI)

| Göstərici | Dəyər |
| :--- | :--- |
| **Nağdsız ödənişlərin payı (%)** | 42.85% |
| **Nağdsız ödənişlərin həcmi (mln. AZN)** | 357.71K |
| **Nağd ödənişlərin həcmi (mln. AZN)** | 275.64K |
| **Ümumi əməliyyat sayı (min)** | 9.42M |
| **Elektron ticarət əməliyyatlarının həcmi** | 297.34K |
| **Nağdsız POS ödənişlərinin həcmi** | 59.67K[cite: 1, 3] |

## 📈 Dashboard Bölmələri və Vizualizasiyalar

### 1. Ümumi Baxış və Zaman Üzrə Dinamika
* **Aylıq/illik dinamika:** 2018-ci ildən 2026-cı ilə qədər nağdsız ödənişlərin payı ~18%-dən ~70%-ə yaxın səviyyəyə yüksəlib[cite: 1].

![Ümumi Baxış və Dinamika](screenshots/overview.png)

### 2. İllik Müqayisə və Regionlararası İnfrastruktur
* **İllər üzrə müqayisə:** 2023-cü ildən etibarən nağdsız ödənişlərin həcmi nağd ödənişləri üstələyir[cite: 2].
* **Regional paylanma:** Ödəniş infrastrukturu (bankomat, ümumi və təmassız POS, özünəxidmət terminalları) əsasən Bakı şəhərində cəmlənib, ardınca Abşeron–Xızı və Gəncə–Daşkəsən iqtisadi rayonları gəlir[cite: 2].
* **İnteraktiv filtr:** İqtisadi rayonlar üzrə dinamik filtrləmə imkanı mövcuddur[cite: 2].

![Regionlararası Müqayisə](screenshots/regions.png)

### 3. Ödəniş Kanalları üzrə Təhlil
* **Kanalların dinamikası:** Elektron ticarət əməliyyatları rəqəmsal ödənişlərin əsas drayveri kimi kəskin artım nümayiş etdirir; digər kanallara POS, özünəxidmət və nağdsız ATM əməliyyatları daxildir[cite: 3].
* **Ümumi pay bölgüsü:** Ümumi ödəniş həcmində nağdsız ödənişlər 56.48%, nağd ödənişlər isə 43.52% təşkil edir (illər üzrə filtrləmə mövcuddur)[cite: 3].

![Ödəniş Kanalları](screenshots/channels.png)

## 📁 Layihənin Strukturu

```text
├── data/                  # İlkin məlumat faylları (CSV / Excel / DB)
├── dashboard/             # Power BI (.pbix) faylı
├── screenshots/           # Dashboard ekran görüntüləri (overview.png, regions.png, channels.png)
└── README.md              # Layihə sənədləşdirməsi