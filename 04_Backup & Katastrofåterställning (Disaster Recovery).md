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
| **Linux (`SRV-01-Lnx`)** | Samba `???` | Komprimerat med `tar` | Automatiserad kl 21.00 varje | Lokalt | Efter varje Boilerroom |
| **Windows (`SRV-02-Win`)** | Shares + System State | Windows Server Backup | Schemalagd kl 21.00 varje | Lokalt | Efter varje Boilerroom |

## Virtuell hårddisk 

Namn & utrymme: `ubuntu-backup.vdi` med 5GB.

Skapade en virtuell hårddisk i VirtualBox för att inte spara backupen på samma disk som operativsystemet. Disken partionerades (`fdisk`) och formaterades (`ext4`). För att disken även skulle vara tillgänglig efter omstart auto-monterades den i `/etc/fstab` till mappen `/mnt/backup/`.

![alt text](image-1.png)

## Säkerhetskopiering Linux
Skapat ett komprimerat arkiv med: ```sudo tar -cvzf /srv/samba/backups/viktig_data_$(date +%Y%m%d).tar.gz /srv/samba/share/```

Verifierade att backup skapats: `ls -lh /srv/samba/backups/`.

### Bild på backup

**Automatiserad backup**   
Backupen är automatiserad via cron `(sudo crontab -e)`. Säkerhetskopieringen sker varje kväll kl 21.00. 

`0 21 * * * tar -czf /srv/samba/backups/viktig_data_$(date +\%Y\%m\%d).tar.gz /srv/samba/share/`

### Bild på automation

## Säkerhetskopiering Windows
Skapat en schemalagd backup via Windows Server Backup. 

Backup location: \\\192.168.50.50\backups

### Bild på backup
![](image-2.png)


## Runbook Linux

##### 1. Hitta filen: 
Lista tillgängliga backuper med `ls -l /mnt/backup/` och välj rätt datum.

##### 2. Packa upp och kör:
 `sudo tar -xvzf /mnt/backup/[filnamn].tar.gz -C /`

##### 3. Verifiera:
Kontrollera att kataloger och filer är på plats med `ls -la [ursprungsmapp]`


## Runbook Windows

##### 1. Identifiera och lokalisera backup:

- Navigera till Windows Sevrer Backup. 
- Klicka på Recover under *Actions* för att starta återställningsproceduren. 

##### 2. Påbörja återställningen:

- Leta rätt på den berörda filen, mappen eller databasen.
 - Välj den senaste godkänt verifierade säkerhetskopian före tidpunkten då felet uppstod. 

##### 3. Genomför återställningen:

- Starta återställningen och följ förloppet i gränssnittet.
- Invänta bekräftelse på att jobbet är slutfört med status "Lyckades / Completed", utan felmeddelande. 

## Testning och verifiering

Varje fredag genomförs ett återställningstest för både Windows och Linux-backuper för att säkerställa att säkerhetskopiorna faktiskt är användbara.


##### Verifiering av återställning i Linux

1. Packa upp backupen i en testmiljö.

2. Verifiera filernas integritet mot orginalet med hjälp av kontrollsumman av `sha256sum`. 


##### Verifiering av återställning Windows

- Öppna den tillfälliga mappen och kontrollera att filerna finns på plats, har rimlig filstorlek och går att öppna utan felmeddelande.
