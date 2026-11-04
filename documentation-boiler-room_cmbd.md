
+-----------------------------------------------------------------------------------+
|                                   #  OBSERVERA  #                                 |
+-----------------------------------------------------------------------------------+
| Detta är en EXEMPEL fil som visar hur innehållet kan se ut i de olika filerna     |
| som visas i förslaget på mappstruktur.                                            |
|                                                                                   |
| Denna fil är till för att ni ska kunna använda strukturen och lägga in/byta ut    |
| innehåll mot er egen miljös mappar, konfigurationer och innehåll.                 |
| Filens innehåll är i Markdown (.md) för att det ska kunna matcha                  |
| era .md filer på github.                                                                    |
+-----------------------------------------------------------------------------------+


## Mappstruktur ########################################################################

├── docs/
│   ├── 01-architecture.md              # Hårdvara, nätverk, servers, klienter
│   ├── 02-identity-access.md           # Identitetshantering, Fildelning & Behörighet (RBAC)
│   ├── 03-server-hardening.md          # CIS Benchmarks/Controls och annan härdning
│   ├── 04-backup-disaster-recovery.md  # Rutiner och konfigurationer för säkerhetskopiering & verifiering
│   ├── 05-ai-log-deviations.md         # Dokumentation av AI-användning & avvikelser
│   └── 06-troubleshooting.md           # Systematisk felsökningslogg
├── scripts/
│   ├── linux/                          # Autoinstall/Bash-skript för Linux
│   └── windows/                        # PowerShell-skript för AD/GPO
└── README.md                           # Huvudsida och övergripande innehållsförteckning


## docs/01-architecture.md #############################
# Innehåll: Hårdvara, nätverk, servers, klienter

**Projekt:** Skämt & Sido Transport AB  
**Senast uppdaterad:** YYYY-MM-DD  
**Ansvarig tekniker:** [Namn / Student / Grupp]

---

## 1. Inventering av Configuration Items (CI)

| CI-ID | Komponentnamn | Roll / Tjänst | OS / Mjukvara | IP-adress / Subnät | Hårdvaruspecifikation / Resurser | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `SRV-01` | `SRV-01-DC` | Active Directory (AD DS), DNS, DHCP | Windows Server 2022 Datacenter | `192.168.10.10/24` | 4 vCPU, 8 GB RAM, RAID 1 (2x 100GB SSD) | Aktiv |
| `SRV-02` | `SRV-02-LNX` | Samba/NFS Fildelning, Web/App | Ubuntu Server 22.04 LTS | `192.168.10.20/24` | 2 vCPU, 4 GB RAM, LVM over RAID 1 (200GB SSD) | Aktiv |
| `SW-01` | `SW01` | Core / Top-of-Rack Switch | Managed Switch OS | `192.168.10.2/24` | 24x 1GbE RJ45 + 4x 10GbE SFP+ | Aktiv |
| `FW-01` | `FW01` | Edge Firewall & Router | OPNsense / Linux Router | `192.168.10.1/24` | Dual NIC, UFW / Stateful Firewall | Aktiv |
| `PWR-01` | `UPS01` | Uninterruptible Power Supply | APC Smart-UPS 1500VA | N/A (Lokal kraft) | 1500 VA / Redundant kraftmatning | Aktiv |

---

## 2. Nätverk & Topologi

* **VLAN / Subnät:** `10.0.10.0/24` (Produktionsservrar)
* **Default Gateway:** `10.0.10.1`
* **DNS-servrar:** `10.0.10.5` (Primary), `10.0.10.1` (Secondary)

---

## 3. Redundans & Tillgänglighet
* **RAID-konfiguration:** RAID 1 för OS-diskar på alla servrar (skydd mot enkeldiskfel).
* **Kraft & Kylning:** Dubbla nätaggregat kopplade mot separata UPS-skenor (N+1).


# docs/02-identity-access.md ###############################
# Innehåll: Identitetshantering, Fildelning & Behörighet (RBAC)

# Identitetshantering, Fildelning & Behörighetsmatris
**Projekt:** Skämt & Sido Transport AB  
**Målmiljö:** Windows Server AD DS (`SRV-01-DC`) & Linux Samba/NFS (`SRV-02-LNX`)  
**Senast uppdaterad:** YYYY-MM-DD  

---

## 1. Active Directory-struktur (Windows Server / Central Identitet)

### Organizational Units (OU)
För att spegla företagets organisation har följande OU-struktur skapats i Active Directory (`namn.local`):
* `SST_Users`
  * `OU=Ledning`


### Säkerhetsgrupper (Security Groups)
* `SG_Ledning_RW`: Medlemmar i företagsledningen.


---

## 2. Linux Systembehörigheter & POSIX-struktur (`SST-LNX01`)

För att tillämpa Least Privilege på Linux-servern tilldelas mappar exakta POSIX-rättigheter och ägarskap kopplat till domängrupperna via Samba/Winbind.

### Lokala Mapprättigheter (POSIX Permissions)

| Mappsökväg | Ägare (User:Group) | POSIX Permissions | Octal | Motivering (Least Privilege) |
| :--- | :--- | :--- | :--- | :--- |
| `/shares/ledning` | `root:"SST\sg_ledning_rw"` | `rwxrwx---` | `770` | Endast ledningen har tillgång. Övriga saknar läsrättighet. |


---

## 3. Samba (SMB) Fildelningskonfiguration (`/etc/samba/smb.conf`)

Utdrag ur den säkrade Samba-konfigurationen som styr nätverksåtkomsten per delad resurs:

[[Configuration file content]]




## docs/03-server-hardening.md ###############################
# Innehåll: CIS Benchmarks/Controls och annan härdning

# CIS Server Hardening & annan härdning
**Målmiljö:** Linux (`SRV-02-LNX`) & Windows Server (`SRV-01-DC`)  
**Standard:** CIS Benchmark Baseline (Anpassad)

---

## 1. Linux Server Härdning (CIS Control Aligned)

| Control ID | Säkerhetsåtgärd | Implementerad metod / Kommando | Status | Verifierad av |
| :--- | :--- | :--- | :--- | :--- |
| **CIS 1.1** | Inaktivera root-inloggning via SSH | `PermitRootLogin no` i `/etc/ssh/sshd_config` | PASS | [Student A] |
| **CIS 1.2** | 
| **CIS 1.3** | 

---

## 2. Windows Server / Active Directory Härdning

| Control ID | Säkerhetsåtgärd | Implementerad metod / GPO | Status | Verifierad av |
| :--- | :--- | :--- | :--- | :--- |
| **CIS 2.1** | Lösenordspolicy (Least Privilege) | GPO: Minst 14 tecken, komplexitetskrav aktiverat | PASS | [Student B] |
| **CIS 2.2** |
| **CIS 2.3** |


## docs/04-backup-disaster-recovery.md #########################
# Innehåll: Rutiner och konfigurationer för säkerhetskopiering & verifiering

# Backup & Katastrofåterställning (Disaster Recovery)
**Projekt:** Skämt & Sido Transport AB  
**Målmiljö:** Linux Fildelning (`SRV-02-LNX`) & Active Directory (`SRV-01-DC`)  
**Senast verifierad:** 2026-10-15  
**Ansvarig tekniker:** [Student D]  

---

## 1. Målsättning & Återställningskrav (RPO / RTO)

För att säkra affärskritiska transportdata, personalregister och konfigurationer tillämpas följande återställningsmål:

[[CONTENT]] 

---

## 2. Backupstrategi & Schemaläggning

Säkerhetskopieringen tillämpar **3-2-1-principen** (3 kopior, 2 olika media, 1 offsite/isolerad plats).

| System | Vad som säkerhetskopieras | Metod / Verktyg | Schema / Frekvens | Lagringsplats |
| :--- | :--- | :--- | :--- | :--- |
| **Linux (`SST-LNX01`)** | Fildelningsresurser (`/shares/`) & `/etc/` | Skriptat med `rsync` / `tar` (komprimerat) | Daglig inkrementell (kl 02:00), Full varje söndag | Dedicated Backup Storage / Remote NAS |


---

## 3. Automatiserad Backuprutin (Linux-skript)

Skriptet har placerats i `scripts/namn.sh` och exekveras via Cron (`conf`):



## docs/05-ai-log-deviations.md #############################
# Innehåll: Dokumentation av AI-användning & avvikelser
# Logg över AI-användning och Källkritisk Verifiering

## Avvikelse 1: Konfiguration av Samba Fildelning
* **Prompt / Fråga till AI:** *"Ge mig en smb.conf för att dela ut mappen /data/ekonomi till gruppen Ekonomi i Ubuntu."*
* **AI-förslag:** 
* **Identifierat Fel / Avvikelse:**
* **Korrigerad Åtgärd:** 
* **Verifierad av:** [Student A / Student B]


## docs/06-troubleshooting.md #############################
# Innehåll: Systematisk felsökningslogg

# Systematisk Felsökningslogg & Metodik
**Projekt:** Skämt & Sido Transport AB   
**Senast uppdaterad:** 2026-10-15  
**Ansvariga:** [Student A, Student B]  

---

## 1. Felsökningsmetodik (Standard Process)

När driftstörningar eller installationsfel uppstår tillämpas följande systematiska arbetsflöde:

1. **Verifiera symtom:** Identifiera exakt vad som inte fungerar (gissa inte).
2. **Logganalys:** Kontrollera system- och tjänsteloggar (`bash`).
3. **Kontroller:**
   * **IP-address:** Kontrollera IP, route och länktillstånd (`bash`).
   * **Transport** Verifiera att tjänsten lyssnar på rätt port (`bash`).
   * **DNS** Testa namnuppslagning och applikationssvar (`bash`).
4. **Brandväggsanalys:** Verifiera att paket inte spärras i brandväggen (`bash`).
5. **Dokumentera & Åtgärda:** Implementera lösning, verifiera drift och dokumentera i denna logg.

* **Lösning:** Adderade regeln i UFW för lokala undernätet:
  ```bash



