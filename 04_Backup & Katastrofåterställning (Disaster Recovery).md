# Backup & Katastrofåterställning (Disaster Recovery)
**Projekt:** Skämt & Sido Transport AB  
**Innehåll:** Rutiner och konfigurationer för säkerhetskopiering & verifiering   
**Målmiljö:** Linux Fildelning (`SRV-02-LNX`) & Active Directory (`SRV-01-DC`)  
**Senast verifierad:** 2026-10-26  
**Ansvarig tekniker:** Blossom Davis  


---

## 1. Målsättning & Återställningskrav (RPO / RTO)

För att säkra affärskritiska transportdata, personalregister och konfigurationer tillämpas följande återställningsmål:

**RPO (Recovery Point Objective):** Acceptabel dataförlust - max h   
Vid en total systemkrasch ska företaget aldrig förlora mer än en dags arbete. Backup sker eftr varje arbetstillfälle. 

**RTO (Recovery Time Objective):** Acceptabel nertid - h   
Vid en systemkrasch ska driftteamet på 5 personer ha återställt Active Directory och fildelningen från backup så att verksamheten kan arbeta igen inom en arbetsdag. 

**Lagringskrav:** Backuper sparas i 30 dagar för att möjliggöra återställning av oavsiktligt raderade filer, samtidigt minimera lagring av personuppgifter enligt GDPR. 

---

## 2. Backupstrategi & Schemaläggning

Säkerhetskopieringen tillämpar **3-2-1-principen** (3 kopior, 2 olika media, 1 offsite/isolerad plats).

| System | Vad som säkerhetskopieras | Metod / Verktyg | Schema / Frekvens | Lagringsplats |
| :--- | :--- | :--- | :--- | :--- |
| **Linux (`SRV-02-LNX`)** | Fildelningsresurser (`/shares/`) & `/etc/` | Skriptat med `rsync` / `tar` (komprimerat) | Daglig inkrementell (efter varje installation), full efter varje arbetstillfälle | Dedicated Backup Storage |
| **Windows (`SRV-01-DC`)** | Hela systemet + System State | Windows Server Backup | Daglig inkrementell (efter varje installation), full efter varje arbetstillfälle | Dedicated Backup Storage |


---

## 3. Automatiserad Backuprutin (Linux-skript)

Skriptet har placerats i `scripts/backup_sst.sh` på Linux Server och exekveras via Cron (`etc/crontab`). 

Skriptet komprimerar ... till en fil med dagens datum. Sedan överförs den filen säkert till backup? sedan raderar skriptet den lokala filen som är äldre än 7 dagar för att spara diskutrymme. Detta loggas i /var/log/...


## 4. Testning och verifiering
Fredagar varje vecka packas Windows och Linux-backupen upp i en testmiljö eller så startas en kopia för att säkerställa att backupen faktiskt går att använda.  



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
