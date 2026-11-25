# Identitetshantering, Fildelning & Behörighetsstruktur.

**Projekt:** Skämt & Sido Transport AB  
**Senast verifierad:** 2026-11-25  
**Ansvarig tekniker:** Dani Amer

## 1. Fildelning i Ubuntu x64-miljön
### SMB-utdelningar
Huvudmappen för fildelningen är placerad på `/srv/samba/share/sst` och innehåller följande undermappar:

* **Ekonomi**
* **Ledning**
* **Lager**
* **Konsult**
* **IT**
* **Gemensam**

Huvudmappen "backup" placerad på `/srv/samba/share/backup` och innehåller följande undermappar:
- **Backup** *(Monterad i Windows Server för lagring av Windows Server Backup)*

### Samba-konfiguration 

* **SGID (2770):** Tillämpat på avdelningsmapparna för att säkerställa att nya filer automatiskt ärver rätt gruppägarskap och att utomstående stängs ute.
* **Grundbehörigheter:** Används för att kontrollera läs-, skriv- och exekveringsrättigheter på rätt nivåer.

### Behörighetsmatris

| Avdelning / Grupp | Egen avdelningskatalog | Övriga avdelningskataloger | Gemensam katalog | 
| ----- | ----- | ----- | ----- | 
| **IT** | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva | 
| **Ekonomi** | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva | 
| **Ledning** | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva | 
| **Lager** | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva | 
| **Konsult** | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva | 


## 2. Identitetshantering, fildelning & behörighetsstruktur i Windows Server 2025-miljön

### Active Directory & Organisatorisk Struktur (OU)
Under domänen (`chaslab.local`) finns enhetliga Organizational Units (OU) för respektive avdelning, uppdelade i underliggande mappar för användare och datorer, samt en separat OU för säkerhetsgrupper:

- **SST** (Företagsrot)
  - **Ekonomi**
    - Användare (`Anna Andersson` / `anna.a`)
    - Datorer (`Ekonomi_klient1`)
  - **IT**
    - Användare (`David Danielsson` / `david.d`)
    - Datorer (`IT_klient1`)
  - **Konsulter**
    - Användare (`Emma Engelsson` / `emma.e`)
    - Datorer (`Konsulter_klient1`)
  - **Lager** *(Lager / Logistik)*
    - Användare (`Cecilia Carlsson` / `cecilia.c`)
    - Datorer (`Lager_klient1`)
  - **Ledning**
    - Användare (`Ben Bengtsson` / `ben.b`)
    - Datorer (`Ledning_klient1`)
  - **Grupper** *(Global Security Groups)*
    - `G_Ekonomi`
    - `G_IT`
    - `G_Konsulter`
    - `G_Lager`
    - `G_Ledning`

![Min skärmbild](Bilder/ActiveDirectoryVy.png)

### SMB-utdelningar via Server Manager
Skapat via Server Manager (File and Storage Services) med egna SMB Shares (Quick) för respektive avdelning på C-disken:
- **Ekonomi**
- **Ledning**
- **Lager**
- **Konsult**
- **IT**

### Behörighetsmatris

| Avdelning / Grupp | Egen avdelningskatalog | Övriga avdelningskataloger | Gemensam katalog | 
| ----- | ----- | ----- | ----- | 
| **IT** | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva | 
| **Ekonomi** | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva | 
| **Ledning** | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva | 
| **Lager** | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva | 
| **Konsult** | Läsa / Skriva | Ingen åtkomst | Läsa / Skriva | 

För att uppnå samma säkerhetsnivå som i Ubuntu har följande åtgärder genomförts under *Permissions -> Customize permissions*:
- **Stängt arv (Disable Inheritance):** Arvet har brutits och befintliga ärvda behörigheter har rensats bort via *Remove all inherited permissions from this object*.
- **AD-gruppstyrning:** Respektive säkerhetsgrupp (t.ex. `G_Ekonomi`) har lagts till med rättigheten **Modify** (Läsa/Skriva) enbart för sin egen avdelningsmapp.
- **Global administrativ behörighet (IT):** Den inbyggda AD-gruppen `Domain Admins` har fulla rättigheter i nätverket. Specifik IT-personal (`David Danielsson`) har lagts till som medlem i gruppen för administrativ åtkomst.

## Säkerhetspolicyer (GPO & FGPP)

För att säkra domänen har kontopolicys konfigurerats enligt **CIS Benchmark** via *Group Policy Management* (`Default Domain Policy -> Computer Configuration -> Policies -> Windows Settings -> Security Settings -> Account Policies`):

### Lösenordspolicy (Password Policy)
- **Minimum Password Length (CIS 1.1.4):** `14 tecken`
- **Maximum Password Age (CIS 1.1.2):** `90 dagar`

### Kontoutlåsning (Account Lockout Policy)
- **Account Lockout Duration (CIS 1.2.1):** `15 minuter`
- **Account Lockout Threshold (CIS 1.2.2):** `5 ogiltiga inloggningsförsök`
- **Allow Administrator Account Lockout (CIS 1.2.3):** `Enabled`
- **Reset Account Lockout Counter After (CIS 1.2.4):** `15 minuter`

### Striktare lösenordskrav för administratörer (FGPP)
Via *Active Directory Administrative Center* (`chaslab -> System -> Password Settings Container`) har en Password Policy skapats och kopplats direkt till gruppen `Domain Admins` (vilket omfattar `David Danielsson`):
- **Namn:** `Admin-Password-Policy`
- **Precedence:** `1`
- **Minimum Password Length:** `20 tecken`
- **Enforce Password History:** `24 lösenord`
- **Maximum Password Age:** `30 dagar`
- **Account Lockout Threshold:** `3 ogiltiga inloggningsförsök`

Syftet med striktare lösenordskrav för administratörer är domänens höga sårbarhet om ett domain admin konto blir kapat.