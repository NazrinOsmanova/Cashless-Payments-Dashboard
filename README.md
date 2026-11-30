# Azərbaycanda Nağdsız Ödənişlərin İnkişafı: Zaman Üzrə Dinamika və Regionlararası Fərqlər

Bu layihə (Power BI / analitik dashboard) Azərbaycanda nağdsız ödənişlərin zaman ərzində dəyişimini, nağd və nağdsız əməliyyat həcmlərinin müqayisəsini, eləcə də iqtisadi rayonlar üzrə ödəniş infrastrukturunun və POS terminalların paylanmasını təhlil edir.

---

## Əsas Göstəricilər (KPI-lar)

| Göstərici | Dəyər |
| :--- | :--- |
| **Nağdsız ödənişlərin payı (%)** | `42.85` |
| **Nağdsız ödənişlərin həcmi** | `357.71K` |
| **Nağd ödənişlərin həcmi** | `275.64K` |
| **Ümumi əməliyyat sayı** | `9.42M` |

---

## Dashboard Bölmələri və Vizualizasiyalar

### 1. Zaman Üzrə Dinamika və Müqayisə
* **Nağdsız ödəniş payının aylıq/illik dinamikası:** 2018-ci ildən 2026-cı ilə qədər nağdsız ödənişlərin payında ardıcıl artım trendi müşahidə olunur (təxminən ~18%-dən ~70%-ə yaxın səviyyəyə doğru yüksəliş).
* **İllər üzrə ödənişlərin müqayisəsi:** *Nağd üzrə ümumi məbləğ* və *Nağdsız üzrə ümumi məbləğ* göstəricilərinin 2018–2026-cı illər üzrə sütunlu müqayisəsi aparılır; 2023-cü ildən etibarən nağdsız ödənişlərin ümumi məbləği nağd ödənişləri əhəmiyyətli dərəcədə üstələyir.

### 2. Regionlararası Infrastruktura və POS Terminallar
* **Regionlar üzrə ödəniş infrastrukturunun müqayisəsi:** İqtisadi rayonlar üzrə **bankomat**, **POS terminal** və **özünəxidmət** (`ozunexidmet`) cihazlarının cəmi müqayisə edilir. Bakı şəhəri infrastruktura görə digər regionlarla müqayisədə kəskin fərqlənir, ardınca Abşeron–Xızı və Gəncə–Daşkəsən gəlir[cite: 2].
* **Regionlar üzrə POS terminalların sayı:** Regionlar üzrə ümumi **POS** (`Sum of pos`) və **təmassız POS** (`Sum of pos_temassiz`) terminallarının sayı yan-yana göstərilir.

### 3. İnteraktiv Filtrləmə (`region`)
Dashboard-da seçilmiş iqtisadi rayon üzrə göstəriciləri filtrləmək üçün **region** seçicisi mövcuddur:
* Abşeron-Xızı
* Bakı
* Dağlıq Şirvan
* Gəncə-Daşkəsən
* Lənkəran-Astara
* Mərkəzi Aran
* Mil-Muğan
* *(Digər regionlar siyahıda davam edir)*

---

## Layihənin Strukturu

```text
├── data/                  # İlkin məlumat faylları (CSV / Excel / DB)
├── dashboard/             # Power BI (.pbix) və ya digər BI faylları
├── screenshots/           # Dashboard ekran görüntüləri
└── README.md              # Layihə sənədləşdirməsi