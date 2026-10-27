# Samba-struktur och behörigheter för Skämt & Sido Transport AB

## Syfte
Syftet med detta upplägg är att säkerställa att varje avdelning enbart ska komma åt sina egna avdelningsfiler. Om något material behöver delas med samtliga anställda, ska det i stället placeras i den gemensamma katalogen.

## 1. Mappstruktur

Huvudmappen för fildelningen är placerad på `/srv/samba/share/sst` och innehåller följande undermappar:

* **Ekonomi**
* **Ledning**
* **Lager**
* **Konsult**
* **Gemensam**

## 2. Behörighetsmatris

| Avdelning / Grupp | Egen avdelningskatalog | Övriga avdelningskataloger | Gemensam katalog | 
| ----- | ----- | ----- | ----- | 
| **IT** (`IT_Bert`) | Läsa / Skriva | Läsa / Skriva | Läsa / Skriva | 
| **Ekonomi** | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva | 
| **Ledning** | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva | 
| **Lager** | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva | 
| **Konsult** | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva | 

## 3. Tekniska principer och säkerhet

* **SGID (2770):** Tillämpat på avdelningsmapparna för att säkerställa att nya filer automatiskt ärver rätt gruppägarskap och att utomstående stängs ute.
* **Grundbehörigheter:** Används för att kontrollera läs-, skriv- och exekveringsrättigheter på rätt nivåer.
* **IT-åtkomst:** IT-användaren (`IT_Bert`) är tillagd i samtliga avdelningsgrupper för att garantera fullständig administrativ åtkomst vid felsökning och support.