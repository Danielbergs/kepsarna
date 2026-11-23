# Backup & Katastrofåterställning 

**Projekt:** Skämt & Sido Transport AB  
**Innehåll:** Rutiner och konfigurationer för säkerhetskopiering & verifiering.  
**Målmiljö:** Linux Fildelning (`Srv-01-Lnx`) & Active Directory (`Srv-02-Win`)  
**Senast verifierad:** 2026-11-23  
**Ansvarig tekniker:** Blossom Davis  

## Målvärden & Återställningskrav

För att säkra affärskritiska transportdata, personalregister och konfigurationer tillämpas följande återställningsmål:

**RPO (Recovery Point Objective):** Acceptabel dataförlust - max 24h\
Vid en total systemkrasch ska företaget aldrig förlora mer än ett dygns arbete.

**RTO (Recovery Time Objective):** Acceptabel nertid - 8h\
Vid en systemkrasch ska teamet ha återställt alla nödvändiga tjänster och system så att verksamheten kan arbeta igen inom en arbetsdag.

**Lagringskrav:** Backuper sparas i 30 dagar för att möjliggöra återställning av oavsiktligt raderade filer, samtidigt minimera lagring av personuppgifter enligt GDPR.


## Backupstrategi & Schemaläggning

| System | Vad som säkerhetskopieras | Metod / Verktyg | Schema / Frekvens | Lagringsplats | Snapshot |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Linux (Srv-01-Lnx)** | Samba-utdelning `/srv/samba/share/` & konfiguration `/etc/samba/` | Komprimerat med `tar` & `SHA-256-kontrollsumma` | Automatiserad kl 21.00 varje kväll (Rensning kl 21.30) | Virtuell disk `/mnt/backup/` | Efter varje Boilerroom |
| **Windows (Srv-02-Win)** | `Shares` & `System State` | Windows Server Backup | Schemalagd kl 21.00 varje kväll | Nätverksdelning `\\192.168.50.50\backups` | Efter varje Boilerroom |

Efter varje Boilerroom har teamet tagit en snapshot för att vid behov återställa den virtuella maskinen efter nya installationer/konfigurationer. 

## Virtuell hårddisk 

Namn & utrymme: `ubuntu-backup.vdi` med 5GB.

Skapade en virtuell hårddisk i VirtualBox för att inte spara backupen på samma disk som operativsystemet. Disken partionerades (`fdisk`) och formaterades (`ext4`). För att disken även skulle vara tillgänglig efter omstart auto-monterades den i `/etc/fstab` till mappen `/mnt/backup/`.

![alt text](image-1.png)

## Säkerhetskopiering Linux
Skapat ett komprimerat arkiv med verifiering genom kommandot:

 ```sudo tar -czf /mnt/backup/viktig_data_$(date +%Y%m%d).tar.gz /srv/samba/share/ /etc/samba/ && sudo sha256sum /mnt/backup/viktig_data_$(date +%Y%m%d).tar.gz | sudo tee /mnt/backup/viktig_data_$(date +%Y%m%d).tar.gz.sha256```


Där `/srv/samba/share/` är företagets delade filer med alla dokument, transportlistor, mappar och arbetsfiler som de anställda sparar på den gemensamma nätverksdelen.

Sedan är `/etc/samba/` Samba-konfigurationen som är själva inställningsfilen (smb.conf) som styr vilka mappar som delas ut i nätverket och vilka behörigheter som gäller.


**Automatiserad backup och rensning**   
Backupen är automatiserad via cron `(sudo crontab -e)`. Varje kväll kl 21.00 skapas en ny backup tillsammans med en SHA-256-kontrollsumma och 21.30 rensas filer som är äldre än 30 dagar bort automatiskt: 

**Daglig backup och SHA-256-kontrollsumma kl. 21.00:** 
```0 21 * * * tar -czf /mnt/backup/viktig_data_$(date +\%Y\%m\%d).tar.gz /srv/samba/share/ /etc/samba/ && sha256sum /mnt/backup/viktig_data_$(date +\%Y\%m\%d).tar.gz > /mnt/backup/viktig_data_$(date +\%Y\%m\%d).tar.gz.sha256```

**Rensade säkerhetskopior och kontrollsummor äldre än 30 dagar kl. 21.30:**
```30 21 * * * find /mnt/backup/ -name "viktig_data_*" -type f -mtime +30 -delete```

### Bild på automation

## Säkerhetskopiering Windows
Skapat en schemalagd backup via Windows Server Backup. den är schemalagd till varje kväll kl 21.00 och då säkerhetskopierar den `Shares` och `System State`.

Backup location: `\\192.168.50.50\backups` (Remote shared folder)


### Bild på backup
![](image-2.png)


## Runbook Linux

##### 1. Hitta filen: 
Lista tillgängliga backuper med `ls -l /mnt/backup/` och välj rätt datum.

##### 2. Packa upp och kör:
 `sudo tar -xvzf /mnt/backup/[filnamn].tar.gz -C /`

##### 3. Verifiera:
Kontrollera att kataloger och filer är på plats med `ls -la [ursprungsmapp]`


***Verifiera filernas integritet mot orginalet med hjälp av kontrollsumman av `sha256sum`.***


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


***Verifiera genom att öppna den tillfälliga mappen och kontrollera att filerna finns på plats, har rimlig filstorlek och går att öppna utan felmeddelande.***
