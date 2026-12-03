# Backup & Katastrofåterställning 

**Projekt:** Skämt & Sido Transport AB  
**Innehåll:** Rutiner och konfigurationer för säkerhetskopiering & verifiering.  
**Målmiljö:** Linux Fildelning (`Srv-01-Lnx`) & Active Directory (`Srv-02-Win`)  
**Senast verifierad:** 2026-11-25  
**Ansvarig tekniker:** Blossom Davis  

## Målvärden & Återställningskrav

För att säkra affärskritiska transportdata, personalregister och konfigurationer tillämpas följande återställningsmål:

**RPO (Recovery Point Objective):** Acceptabel dataförlust - max `24h`\
Vid en total systemkrasch ska företaget aldrig förlora mer än ett dygns arbete.

**RTO (Recovery Time Objective):** Acceptabel nertid - `8h`\
Vid en systemkrasch ska teamet ha återställt alla nödvändiga tjänster och system så att verksamheten kan arbeta igen inom en arbetsdag.

**Lagringskrav:** Backuper sparas i `30 dagar` för att möjliggöra återställning av oavsiktligt raderade filer, samtidigt minimera lagring av personuppgifter enligt GDPR.


## Backupstrategi & Schemaläggning

| System | Vad som säkerhetskopieras | Metod / Verktyg | Schema / Frekvens | Lagringsplats | Snapshot |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Linux (Srv-01-Lnx)** | Samba-utdelning `/srv/samba/share` | Komprimerat med `tar` & `SHA-256-kontrollsumma` | Manuell 1 gång i veckan | Virtuell disk `/mnt/backup/` | Efter varje Boilerroom |
| **Windows (Srv-02-Win)** | `Shares` & `System State` | Windows Server Backup | Schemalagd kl 21.00 varje kväll | Nätverksdelning `\\192.168.50.50\backups` | Efter varje Boilerroom |

Efter varje Boilerroom har teamet tagit en snapshot för att kunna återställa den virtuella maskinen vid fel. 

## Virtuell hårddisk 

Namn & utrymme: `ubuntu-backup.vdi` med 5GB.

Skapade en virtuell hårddisk i VirtualBox för att inte spara backupen på samma disk som operativsystemet. Disken partionerades (`fdisk`) och formaterades (`ext4`). För att disken även skulle vara tillgänglig efter omstart auto-monterades den i `/etc/fstab` till mappen `/mnt/backup/`.

![etc-fstab](Bilder/etc-fstab.png)

## Säkerhetskopiering Linux
Skapat ett komprimerat arkiv genom kommandot:

`sudo tar -cvzf /mnt/backup/sst_backup_$(date +%Y%m%d).tar.gz /srv/samba/share/`


Där `/srv/samba/share/` är företagets delade filer med alla dokument, transportlistor, mappar och arbetsfiler som de anställda sparar på den gemensamma nätverksdelen.

![tree-srv-samba](Bilder/tree-srv-samba.png)

## Säkerhetskopiering Windows
Skapat en schemalagd backup via Windows Server Backup. Den är schemalagd till varje kväll kl 21.00 och då säkerhetskopierar den `Shares` och `System State`.

Backup location: `\\192.168.50.50\backups` (Remote shared folder)

![backup-schedule](Bilder/backup-schedule.png)


## Runbook Linux

##### 1. Hitta filen: 
Lista tillgängliga backuper med `ls -l /mnt/backup/` och välj rätt datum.

##### 2. Packa upp och kör:
 `sudo tar -xvzf /mnt/backup/sst_backup_[datum].tar.gz -C /`

*Notera: byt ut `[datum]` till samma som den valda filen heter.*

##### 3. Verifiera:
Kontrollera att kataloger och filer är på plats med `ls -la /srv/samba/share/sst`.


***Verifiera filernas integritet mot orginalet med hjälp av kontrollsumman av `sha256sum`.***
```sudo sha256sum -c /mnt/backup/sst_backup_[datum].tar.gz.sha256```

## Runbook Windows

##### 1. Identifiera och lokalisera backup:

- Navigera till Windows Server Backup. 
- Klicka på Recover under *Actions* för att starta återställningsproceduren. 

##### 2. Påbörja återställningen:

- Leta rätt på den berörda filen, mappen eller databasen.
 - Välj den senaste godkänt verifierade säkerhetskopian före tidpunkten då felet uppstod. 

##### 3. Genomför återställningen:

- Starta återställningen och följ förloppet i gränssnittet.
- Invänta bekräftelse på att jobbet är slutfört med status "Lyckades / Completed", utan felmeddelande. 


***Verifiera genom att öppna den tillfälliga mappen och kontrollera att filerna finns på plats, har rimlig filstorlek och går att öppna utan felmeddelande.***
