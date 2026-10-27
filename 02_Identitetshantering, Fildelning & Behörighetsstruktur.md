# Samba-struktur och behörigheter för Skämt & Sido Transport AB

Detta dokument utgör ett kortare utdrag över filserverns nätverksstruktur och behörighetsmodell för delningen (`sst`).

## 1. Mappstruktur
Huvudmappen för fildelningen är placerad på `/srv/samba/share/sst` och innehåller följande undermappar:
* **Ekonomi**
* **Ledning**
* **Lager**
* **Konsult**
* **Gemensam**

## 2. Behörighetsmatris

| Avdelning / Grupp | Huvudmapp (`sst`) | Egen avdelningskatalog | Övriga avdelningskataloger | Gemensam katalog |
| :--- | :--- | :--- | :--- | :--- |
| **IT** (`IT_Bert`) | Läsa / Skriva | Läsa / Skriva | Läsa / Skriva | Läsa / Skriva |
| **Ekonomi** | Endast läsa / Bläddra | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva |
| **Ledning** | Endast läsa / Bläddra | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva |
| **Lager** | Endast läsa / Bläddra | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva |
| **Konsult** | Endast läsa / Bläddra | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva |

## 3. Tekniska principer och säkerhet
* **SGID (2770):** Tillämpat på avdelningsmapparna för att säkerställa att nya filer automatiskt ärver rätt gruppägarskap och att utomstående stängs ute.
* **Sticky bit (1777 / 2755):** Används på lämpliga nivåer för att kontrollera skriv- och raderingsrättigheter.
* **IT-åtkomst:** IT-användaren (`IT_Bert`) är manuellt tillagd som medlem i samtliga avdelningsgrupper för att garantera fullständig administrativ åtkomst till alla undermappar.