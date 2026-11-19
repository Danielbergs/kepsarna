# Backup & Katastrofåterställning 

**Projekt:** Skämt & Sido Transport AB  
**Innehåll:** Rutiner och konfigurationer för säkerhetskopiering & verifiering.  
**Målmiljö:** Linux Fildelning (`SRV-02-LNX`) & Active Directory (`SRV-01-DC`)  
**Senast verifierad:** 2026-11-17  
**Ansvarig tekniker:** Blossom Davis  

## Målvärden & Återställningskrav

För att säkra affärskritiska transportdata, personalregister och konfigurationer tillämpas följande återställningsmål:

**RPO (Recovery Point Objective):** Acceptabel dataförlust - max 24h\
Vid en total systemkrasch ska företaget aldrig förlora mer än ett dygns arbete.

**RTO (Recovery Time Objective):** Acceptabel nertid - 8h\
Vid en systemkrasch ska teamet ha återställt alla nödvändiga tjänster och system så att verksamheten kan arbeta igen inom en arbetsdag.

**Lagringskrav:** Backuper sparas i 30 dagar för att möjliggöra återställning av oavsiktligt raderade filer, samtidigt minimera lagring av personuppgifter enligt GDPR.


## Backupstrategi & Schemaläggning

Säkerhetskopieringen tillämpar ingen konkret metod men gruppens alla medlemmar har installerat och konfigurerat varsin virtuell maskin med samma installation vilket gör att det finns backup på en annan plats. Efter varje Boilerroom har även teamet tagit en snapshot för att spara den nya installationen/konfigurationen.


| System | Vad som säkerhetskopieras | Metod / Verktyg | Schema / Frekvens | Lagringsplats |
| :--- | :--- | :--- | :--- | :--- |
| **Linux (`SRV-02-LNX`)** | Fildelningsresurser (`/shares/`) & `srv/samba/share/sst` | Skriptat med `rsync` / `tar` (komprimerat) | Manuell, full efter varje arbetstillfälle | Lokalt |
| **Windows (`SRV-01-DC`)** | Shares + System State | Windows Server Backup | Schemalagd, full backup varje söndag kl. 21.00 | Centralt |


## Testning och verifiering

Fredagar varje vecka packas Windows och Linux-backupen upp i en testmiljö eller så startas en kopia för att säkerställa att backupen faktiskt går att använda.

## Runbook Linux

Skriptet har placerats i `/sökväg/sökväg` på Linux Server och utförs manuellt eller via Cron (`/etc/crontab`).

1. Identifiera rätt backup-fil
Kontrollera namnet på den senaste säkerhetskopian:   
`ls -l /mnt/backup`

2. Genomför återställningen
Använd `tar` för att packa upp arkivet från rot-katalogen.  
Byt ut datum mot det faktiska filnamnet:  
`sudo tar -xvzf /mnt/backup/?????_$(date +%Y%m%d).tar.gz -C /sökväg/backup/`

3. Verifiera katalog och filer
Kontrollera att katalogen och filerna är tillbaka:   
`ls -l /sökväg/backup/` 

4. Kontrollera filernas integritet
Läs innehållet i en av testfilerna för att säkerställa datan är intakt:  
`cat /sökväg/sökväg/` 

#### Simulera incident och Återställ

1. Radera ursprungskatalogen (Dataförlust):
    Bash

rm -rf /home/student/viktig_data/

1. Återställ data från arkivet till ursprungsplatsen (vi använder -C / eftersom tar sparade de absoluta sökvägarna från /home/...):
    Bash

sudo tar -xvzf /mnt/backup/viktig_data_$(date +%Y%m%d).tar.gz -C /

1. Verifiera att filerna är tillbaka:
    Bash

ls -l /home/student/viktig_data/
cat /home/student/viktig_data/fil1.txt

* Snabbinstruktion för återställning (3 steg):

    1. Identifiera rätt datum för backupen under /mnt/backup/ med kommandot ls -l /mnt/backup/.
    2. Kör återställningskommandot: sudo tar -xvzf /mnt/backup/[filnamn].tar.gz -C /
    3. Navigera till ursprungsmappen och verifiera dataintegriteten (t.ex. ls -la /home/student/viktig_data/).



<<<<<<< HEAD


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

=======
### Återställningsprocedur????


# Sammanfatta nedan
Övning 2 - Genomföra och verifiera återställning i VM

Mål: Praktiskt skapa en säkerhetskopia av en viktig katalog på din Ubuntu VM, simulera en dataförlust genom att radera katalogen, samt genomföra och verifiera återställningen enligt en strukturerad rutin (kursmål 10 och 12).

Huvudmoment och instruktioner

    Skapa testdata

        Skapa en eller flera kataloger, tex /home/student/viktig_data/ och lägg till tre testfiler med textinnehåll.

    Genomför säkerhetskopiering (tar eller rsync)

        Skapa ett komprimerat arkiv av katalogen och spara det på vår separata backup-disk (/mnt/backup/)

        sudo tar -cvzf /mnt/backup/viktig_data_$(date +%Y%m%m).tar.gz /home/student/viktig_data/

    Simulera incident (Dataförlust)

        Radera ursprungskatalogen permanent:

        rm -rf /home/student/viktig_data/

    Återställ data & Verifiera integritet

        Återställ arkivet till sin ursprungliga plats.

        Verifiera att alla tre filer finns kvar och att innehållet i dem stämmer överens med originalfilerna.

    Dokumentera rutinen
    Dokumentera den tekniska rutinen för backup och återställning så att arbetet kan utföras på samma sätt varje gång.

    Hur gör man för att utföra backup? vad används för typ av filnamn? vart ska backups sparas?  

    Beskriv kort vem i verksamheten som ansvarar för rutinen (vilken avdelning ansvarar att backups görs och att de fungerar?)

    Hur ofta kontrolleras backupen? var dokumentationen ska finnas?

    Skriv en enkel instruktion för återställning från arkivet (din backupade fil.tar.gz), till exempel i 3–5 steg.
>>>>>>> d702114aa2cba80fcbf89757b26f08084d9ee66d
