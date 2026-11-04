# Identitetshantering, Fildelning & Behörighetsstruktur.

## Syfte
Syftet med detta upplägg är att säkerställa att varje avdelning enbart ska komma åt sina egna avdelningsfiler. Om något material behöver delas med samtliga anställda, ska det i stället placeras i den gemensamma katalogen.

## 1. Mappstruktur

Huvudmappen för fildelningen är placerad på `/srv/samba/share/sst` och innehåller följande undermappar:

* **Ekonomi**
* **Ledning**
* **Lager**
* **Konsult**
* **IT**
* **Gemensam**

### Windows Server 2025 (SMB-utdelningar via Server Manager)
Skapat via Server Manager (File and Storage Services) med egna SMB Shares (Quick) för respektive avdelning på C-disken:
- **Ekonomi**
- **Ledning**
- **Lager**
- **Konsult**
- **IT**

### Active Directory & Organisatorisk Struktur (OU)

Under domänen finns enhetliga Organizational Units (OU) för respektive avdelning, uppdelade i underliggande mappar för användare och datorer:

* **SST** (Företagsrot)
  * **Ekonomi**
    * Användare (innehåller t.ex. Anna Andersson)
    * Datorer
  * **IT**
    * Användare
    * Datorer
  * **Konsulter**
    * Användare
    * Datorer
  * **Lager**
    * Användare
    * Datorer
  * **Ledning**
    * Användare
    * Datorer
  * **Grupper** (innehåller Active Directory Grupper/Global Security Groups)  
    * G_Ekonomi
    * G_IT
    * G_Konsulter
    * G_Lager
    * G_Ledning

![Min skärmbild](Bilder/ActiveDirectoryVy.png)

## 2. Behörighetsmatris

| Avdelning / Grupp | Egen avdelningskatalog | Övriga avdelningskataloger | Gemensam katalog | 
| ----- | ----- | ----- | ----- | 
| **IT** (`Via ACL`) | Läsa / Skriva | Läsa / Skriva | Läsa / Skriva | 
| **Ekonomi** | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva | 
| **Ledning** | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva | 
| **Lager** | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva | 
| **Konsult** | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva | 


## 3. Tekniska principer och säkerhet

* **SGID (2770):** Tillämpat på avdelningsmapparna för att säkerställa att nya filer automatiskt ärver rätt gruppägarskap och att utomstående stängs ute.
* **Grundbehörigheter:** Används för att kontrollera läs-, skriv- och exekveringsrättigheter på rätt nivåer.
* **ACL (Access Control Lists)** Ger IT-gruppen fulla rättigheter i varje avdelningsmapp, både på befintliga och framtida filer.

### För Windows Server 2025-miljön (CIS Benchmark-anpassat):
- **Stängt arv (Disable Inheritance):** På respektive mapps säkerhetsinställningar (*Permissions -> Customize permissions*) har arvet brutits och gamla arv rensats bort genom valet *Remove all inherited permissions from this object*.
- **AD-gruppstyrning:** Åtkomst ges via våra Active Directory-grupper (t.ex. `G_Ekonomi`, `G_Konsult`) med rättigheterna läsa och skriva.
- **Global administrativ behörighet (IT):** Den inbyggda AD-gruppen `Domain Admins` har fulla rättigheter i nätverket. Specifik IT-personal (exempelvis David Danielsson)