# Backup & Katastrofåterställning 

**Projekt:** Skämt & Sido Transport AB  
**Innehåll:** Rutiner och konfigurationer för säkerhetskopiering & verifiering.  
**Målmiljö:** Linux Fildelning (`SRV-02-LNX`) & Active Directory (`SRV-01-DC`)  
**Senast verifierad:** 2026-11-17  
**Ansvarig tekniker:** Blossom Davis  


# Backup specifikation

* Vad säkerhetskopieras (system, filer och konfigurationer)?
* Hur ofta och vilken typ (fullständig/inkrementell/differentiell)?
* Var lagras kopiorna (lokalt, moln, offline) och hur länge sparas de (gallring/retention)?
* Hur ofta säkerställs det att backupen fungerar?

## Målvärden & Återställningskrav

För att säkra affärskritiska transportdata, personalregister och konfigurationer tillämpas följande återställningsmål:

| Prioritet | System/Tjänst | RTO (Downtime) |
| :--- | :--- | :--- |
| Kritiskt | Affärssystem/databas | < ? tim |
| Hög | E-post & identitet | < ? tim |
| Hög | Fildelning/dokument | < ? tim |
| Medium | Intranät | < ? tim |

**RPO (Recovery Point Objective):** Acceptabel dataförlust - max h\
Vid en total systemkrasch ska företaget aldrig förlora mer än en dags arbete. Backup sker efter varje arbetstillfälle.

**RTO (Recovery Time Objective):** Acceptabel nertid - h\
Vid en systemkrasch ska driftteamet på 5 personer ha återställt Active Directory och fildelningen från backup så att verksamheten kan arbeta igen inom en arbetsdag.

**Lagringskrav:** Backuper sparas i X dagar för att möjliggöra återställning av oavsiktligt raderade filer, samtidigt minimera lagring av personuppgifter enligt GDPR.


## Backupstrategi & Schemaläggning

Säkerhetskopieringen tillämpar **3-2-1-principen** (3 kopior, 2 olika media, 1 offsite/isolerad plats).

| System | Vad som säkerhetskopieras | Metod / Verktyg | Schema / Frekvens | Lagringsplats | Snapshot |
| :--- | :--- | :--- | :--- | :--- |:--- |
| **Linux (`SRV-02-LNX`)** | Fildelningsresurser (`/shares/`) & `/etc/` | Skriptat med `rsync` / `tar` (komprimerat) | Daglig inkrementell (efter varje installation), full efter varje arbetstillfälle | Dedicated Backup Storage | Efter varje ny installation eller konfiguration |
| **Windows (`SRV-01-DC`)** | Shares-mappar + System State | Windows Server Backup | Full backup varje söndag 21.00 | Dedicated Backup Storage | Efter varje ny installation eller konfiguration |


# ^^^ ändra till samma inställningar i windows server !!!


## Testning och verifiering

Fredagar varje vecka packas Windows och Linux-backupen upp i en testmiljö eller så startas en kopia för att säkerställa att backupen faktiskt går att använda.


## Runbook Linux

Skriptet har placerats i `sökväg/sökväg ` på Linux Server och utförs manuellt eller via Cron (`etc/crontab`).

1. Identifiera rätt backup-fil
Kontrollera namnet på den senaste säkerhetskopian:   
`ls -l mnt/backup`

2. Genomför återställningen
Använd `tar` för att packa upp arkeivet från rot-katalogen.  
Byt ut datum mot det faktiska filnamnet:  
`sudo tar -xvzf /mnt/backup/?????_$(date +%Y%m%d).tar.gz -C /sökväg/backup/`

3. Verifiera katalog och filer
Kontrollera att katalogen och filerna är tillbaka:   
`ls -l /sökväg/backup/` 

4. Kontrollera filernas integritet
Läs innehållet i en av testfilerna för att säkerställa datan är intakt:  
`cat /sökväg/sökväg/` 


## Runbook Windows

Förberedelser:

- Kontrollera att du har administratörsbehörighet till backup-systemet eller är medlem i gruppen Backup Operators.
- Kontrollera att backupdisken/nätverksdelningen där säkerhetskopian finns är ansluten ocg tillgänglig. 
- Kontrollera att det finns tillräckligt med lagringsutrymme på målytan dit filerna ska återställas. 


##### 1. Identifiera och lokalisera backup

- Logga in i Windows Server maskinen.
- Öppna Server Manager --> sedan Tools --> och välj Windows Sevrer Backup. 
- KLicka på Recover under *Actions* för att starta återställningsproceduren. 
- Välj rätt server eller *"A backup is stored on antoher loction"* och klicka på next. 

**Verifikation:** Guiden visar en kalender med datum och tillgängliga säkerhetskopior med fetmarkering. 

##### 2. Välj återställningsmål

- Leta rätt på den berörda filen, mappen eller databasen.
 - Välj den senaste godkänt verifierade säkerhetskopian före tidpunkten då felet uppstod.
- Markera filerna, mapparna och databaser som ska återskapas. 


##### 3. Genomför återställningen

- Välj att återställa till en alternativ plats.
- Starta återställningen och följ förloppet i gränssnittet.
- Invänta bekräftelse på at jobbet är slutfört med status "Lyckades / Completed", utan felmeddelande. 

##### 4. Verifiera och flytta till produktion

- Öppna den tillfälliga mappen och kontrollera att filerna finns på plats, har rimlig filstorlek och går att öppna utan felmeddelande.
- Meddela eventuella berörda användare att filerna nu läggs tillbaka. 
- Kopiera (eller flytta) den verifierade datan från den tillfälliga mappen till sin ordinarie plats i produktionsmiljön. 

##### 5. Städa upp och dokumentera

- Radera de tillfälliga filerna så att gammal data inte ligger kvar i onödan. 
- Dokumentera återställningen i driftloggen eller ärendehanteringssytemet.   
Ange där: datum och tidpunkt för återställningen, vilken data som återställdes och från vilken säkerhetskopia samt vad orsaken till återställningen. 


--- 


### Alternativ runbook (procedur)

1. Besluta om start: bedöm skada/incident och kontakta relevanta intressenter. 
2. Förbered den nya miljön: Starta isolerad miljö och kontrollera nätverk och behörigheter.
3. Välj backup: Hitta den senast godkända och verifierade säkerhetskopian.
4. Återställ data: Läs tillbaka filer mm från samma tidpunkt. 
5. Starta systemet: Dra igång server, applikationer, certifikat och kopplingar. 
6. Testa miljön: Kontrollera att kärnfunktioner fungerar. 
7. Öppna tjänsten: Släpp in resten av verksamheten och informera om begränsningar. 
8. Stäm av manuellt arbete: Lägg in uppgifter som registrerats manuellt under avbrottet. 
