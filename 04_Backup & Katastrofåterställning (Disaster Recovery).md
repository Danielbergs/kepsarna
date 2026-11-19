# Backup & Katastrofåterställning 

**Projekt:** Skämt & Sido Transport AB  
**Innehåll:** Rutiner och konfigurationer för säkerhetskopiering & verifiering.  
**Målmiljö:** Linux Fildelning (`Srv-01-Lnx`) & Active Directory (`Srv-02-Win`)  
**Senast verifierad:** 2026-11-19  
**Ansvarig tekniker:** Blossom Davis  

## Målvärden & Återställningskrav

För att säkra affärskritiska transportdata, personalregister och konfigurationer tillämpas följande återställningsmål:

**RPO (Recovery Point Objective):** Acceptabel dataförlust - max 24h\
Vid en total systemkrasch ska företaget aldrig förlora mer än ett dygns arbete.

**RTO (Recovery Time Objective):** Acceptabel nertid - 8h\
Vid en systemkrasch ska teamet ha återställt alla nödvändiga tjänster och system så att verksamheten kan arbeta igen inom en arbetsdag.

**Lagringskrav:** Backuper sparas i 30 dagar för att möjliggöra återställning av oavsiktligt raderade filer, samtidigt minimera lagring av personuppgifter enligt GDPR.


## Backupstrategi & Schemaläggning

Säkerhetskopieringen tillämpar ingen konkret metod som (3-2-1) men teamets alla medlemmar har installerat och konfigurerat varsin virtuell maskin med samma installation, vilket gör att det finns en "backup" på en annan plats.

 Efter varje Boilerroom har även teamet tagit en snapshot för att spara den senaste versionen av den virtuella maskinen efter nya installationer/konfigurationer.


| System | Vad som säkerhetskopieras | Metod / Verktyg | Schema / Frekvens | Lagringsplats | Snapshot |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Linux (`SRV-01-Lnx`)** | Fildelningsresurser `???` | Komprimerat med `tar` | Automatiserad kl 21.00 varje | Lokalt | Efter varje Boilerroom |
| **Windows (`SRV-02-Win`)** | Shares + System State | Windows Server Backup | Schemalagd kl 21.00 varje | Lokalt | Efter varje Boilerroom |

## Virtuell hårddisk 

Namn & utrymme: `ubuntu-backup.vdi` med 5GB.

Skapade en virtuell hårddisk i VirtualBox för att inte spara backupen på samma disk som operativsystemet. Disken partionerades (`fdisk`), formaterades (`ext4`) och kopplades till Samba mappen `/srv/samba/backups`. 

![alt text](image.png)

För att disken även skulle vara tillgänglig efter omstart auto-monterades den i `/etc/fstab`.


## Säkerhetskopiering Linux
Skapa ett komprimerat arkiv med: ```sudo tar -cvzf /srv/samba/backups/viktig_data_$(date +%Y%m%d).tar.gz /srv/samba/share/```

Verifiera att backup skapats: `ls -lh /srv/samba/backups/`.


**Automatisera backup**   
Öppna crotab: `sudo crontab -e`

Och lägg in följande rad: `0 21 * * * tar -czf /srv/samba/backups/viktig_data_$(date +\%Y\%m\%d).tar.gz /srv/samba/share/`



## Runbook Linux

1. Hitta filen: Lista tillgängliga backuper med `ls -l /mnt/backup/` och välj rätt datum.

2. Packa upp och kör: `sudo tar -xvzf /mnt/backup/[filnamn].tar.gz -C /`

3. Verifiera: Kontrollera att kataloger och filer är på plats med `ls -la [ursprungsmapp]`



## Runbook Windows

Förberedelser:

- Kontrollera att du har administratörsbehörighet till backup-systemet eller är medlem i gruppen Backup Operators.
- Kontrollera att backupdisken/nätverksdelningen där säkerhetskopian finns är ansluten och tillgänglig. 
- Kontrollera att det finns tillräckligt med lagringsutrymme på målytan dit filerna ska återställas. 


##### 1. Identifiera och lokalisera backup

- Logga in i Windows Server maskinen.
- Öppna Server Manager --> sedan Tools --> och välj Windows Sevrer Backup. 
- KLicka på Recover under *Actions* för att starta återställningsproceduren. 
- Välj rätt server eller *"A backup is stored on antoher loction"* och klicka på next. 

 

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



## Testning och verifiering

Varje fredag genomförs ett återställningstest för både Windows och Linux-backuper för att säkerställa att säkerhetskopiorna faktiskt är användbara:

1. Packa upp backupen i en testmiljö.

2. Verifiera filernas integritet mot orginalet med hjälp av kontrollsummor (`sha256sum`). 
