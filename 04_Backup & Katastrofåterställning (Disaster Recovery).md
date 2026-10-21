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
