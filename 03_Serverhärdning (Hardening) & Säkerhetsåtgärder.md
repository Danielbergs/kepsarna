## Skämt & Sido AB Transport
**Innehåll:** Rutiner och konfigurationer för säkerhetskopiering & verifiering   
**Målmiljö:** Server härdning & säkerhetsåtgärder
**Senast verifierad:** 2026-10-26  
**Ansvarig tekniker:** Oscar Wallin  


---
## System av behörigheter
På vår linuxserver har vi satt upp grupper (IT, Ekonomi, Lager, Ledning) och skapat mappar enligt för avdelningarna (IT, Ekonomi, Lager, Ledning, Gemensam) där rättigheterna är satt enligt följande kommandon
(Group mappen)
sudo chown root:gruppnamn /srv/samba/share/sst/gruppnamn
(SetGID) 
sudo Chmod 2770 /srv/samba/share/sst/gruppnamn
på gemensamma mappen (Sticky bit) 
sudo Chmod 1777 /srv/samba/share/sst/gemensam


## 1. Syfte och Mål
Detta dokument beskriver praktiska systemkonfigurationen och de säkerhetsåtgärder (hardening) som implementeras på servrarna för SST "Skämt & Sido Transport AB". Arbetet omfattar två serversystem, en Linux-baserad server som agerar som fil/webbserver och en Windows Server utrustad med Active Directory, för att säkerställa spårbarhet på nätverks- och säkerhetskonfigurationer i enlighet med företagts krav på driftdokumtentation.

### 1.1 Syftet med serverhärdning (Hardening)
Syftet med serverhärdning i detta projekt är att lära sig hur härdning fungerar och hur man sätter upp IT-infrastrukturen så att den håller branchstandaren av följande minimera systemens attackyta, infrastrukturen är robust, säker & motståndskraftlig. Detta görs genom implementera proaktiva säkerhetsåtgärder så att vi uppnår föjande punkter.
- Principen aom minsta möjliga privilegium (PoLP): Genom uppsättnng i filrättigheter i Linux (SetGID, ACL) och avdelsningsanpassad behörighetsstyrning i Windows Server. Detta säkerställer vi genom att användare i varde avdelning har endast tillgång till exakt den data och de systemresurser de behöver för arbetsuppgifter.
- Dataintegritet och avdelningisolering: Genom att seperera avdelningarnas ytor skyddas företagets information mellan avdelningarna Lagerarbetare kan inte gå in och kolla på exempelvis Ekonomi eller Ledning. Detta fungerar även som skydd mot obehörig åtkomst ifall något intrång kommer in i en avdeling isoleras den till den avdelningen eller oavsiklig modifiering eller radering av filer sedan är en säkerhets punkt även skyddat via "Sticky bit".
- Minimerad attackyta & skydd mot intrång: Härdningsriklinjerna baserade på branchstandarden (CIS Benchmarks) via Group Policys Objects (GPO), förhindrar vi vanliga angreppsmetoder exempelvis "brute-force och passward spraying" via strikta krav på lösenordkomplexitet, ålder och kontoutlåsning vid misslyckade försök.

## 2. Härdning av Linux-server (Ubuntu)

### 2.1 System- och kärnhärdning utifrån (CIS Benchmark 1.1.1)
För att minska serverns attackyta har vi blockerat och inaktiverat moduler i linux kärna via /etc/modprobe.d/disable-filesystems.conf, genom att dirigera laddningen till /bin/false.
Blockerade filsystem: cramfs, freevxfs, hfs, hfsplus

[
blacklist cramfs
install cramfs /bin/false
blacklist freevxfs
install freevxfs /bin/false
blacklist hfs
install hfs /bin/false
blacklist hfsplus
install hfsplus /bin/false
]

- Verifiering: sudo modprobe -n -v cramfs 
Svar: install /bin/false

### 2.2 Nätverkssäkerhet  och brandvägg (UFW)
Serverns brandvägg (Uncomplicated Firewall) är konfigurerad utifrån principen default deny för all inkommande trafik. Endast nödvändiga portar för administration, webb och fildelning har öppnats.

[
sudo:

ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow 137,138/udp
ufw allow 139,445/tcp
ufw enable
]

- Verifiering: sudo ufw status verbose
Svar: active och blockerar all oönskad inkommande trafik.

### 2.3 Härdning av SSH-tjänsten (/etc/ssh/sshd_config)
För att förhindra obehöriga fjärråtkomst och brute-force-attacker har SSH-servern konfigurerats enligt följande.

- PermitRootLogin no - Direkt inloggning som root är förbjuden, adminstratörer loggar in med personliga konton och använder "sudo" då inget fel ska kunna göras lätt
- MaxAuthTries 3 - Begränsat antalet misslyckande inloggningsförsök per anslutning till 3
- PasswordAuthentication yes - (egentligen kan man skriva "no"  # Används när SSH-nycklar har konfigurerats)
- Filbehörigheter: ~/.ssh är låst till 700 (drwx-------) och ~/.ssh/authorized_keys till 600 (-rw------)

### 2.4 Konto-, Lösenords- & filsystemssäkerhet

Vi har satt en lösenordspolicy enligt cis benchmark enligt följande för att hålla en bra branchstandard.
[
PASS_MAX_DAYS   90
PASS_MIN_DAYS   7
PASS_WARN_AGE   14
]

Sedan har vi satt att känsliga systemfiler såsom /etc/shadow har säkrats med ägarskapet root:root och rättigheter 600 så att inga vanliga användare kan läsa lösenordshashar

För att automatisera säkerhetsuppdateringar installerades paketet unattended-upgrades och aktiverades för att automatisk installera säkerhetspatchar.

Kontroll av SUID/SGID har systemet genomsökts efter obehöriga användare som kan köra root, via "sudo find / -type f -perm -4000"

### 2.5 Behörighetsstruktur och samba-utdelning
På Linux-servern har avdelningsgrupper (IT, Ekonomi, Ledning, Lager, Konsulter) skapats och kopplats till en isolerad mappstruktur under (/srv/samba/share/sst)

| Mapp/sökväg | Ägare:Grupp | Rättigheter | Teknisk Funktion |
| :--- | :--- | :--- | :--- |
| /srv/samba/share/sst | root:root | 755 | Tillåter användare att lista och passera rotmappen men hindrar ändrigar direkt i root |
| /srv/samba/share/sst/<Avdelning> | root:<Avdelning> | 2770 (SetGID) | SetGid tvingar alla nya filer/mappar att ärva avdelningens gruppägarskap. Övriga nekas åtkomst |
| /srv/samba/share/sst/Gemensam | root:root | 1777 (sticky bit) | Sticky bit gör att alla kan skapa filer, men endast filens ägare (eller root) kan radera/döpa om egna filer. |
| /srv/samba/backup | backupuser:backupuser | 700 | Dedikerad, isolerad lagringsyta för backupsystemen via Windows Server Backup via ett systemkonto utan skaltillgång (/sbin/nologin) |

- Adminstativ åtkomst via ACL:gruppen IT har tilldelats (rwx) rättigheter över hela systemet /srv/samba/share/sst/ med hjälp av setfacl -R -m g:IT:rwx och setfacl -R -d -m g:IT:rwx. Detta get att IT får full adminstrativ åtkomst utan att ändra avdelsingen ordinare gruppägare under drift.

- Samba-Konfiguration (/etc/samba/smb.conf): gästinloggniing är helt avstängd och samba tringar fram restriktiva fil- och mappmakser

[
guest ok = no
create mask = 0660
directory mask = 2770
]

### Säkerhetsgransking (Lynis)
Servern har granskats med verktyget Lynis via kommandot, sudo lynis audit system. För att identifiera avvikelser mot branchstandard samt verifiera effekten av genomförda härdningsåtgärdet.

## 3 Härdning av Windows Server (Active Directory)

### 3.1 Struktur av delegering (OU & AD-grupper)
Active directory är tjänst i windows server som struktuerat bygger upp organisionsenheter för varje avdelning (IT, Ekonomi, Ledning, Lager, Konsulter). Uppdelade i under organisionsenheter för användare och datorer, samt en dedikerad OU för säkerhetsgrupper.

- Prinsipen om minsta privilegium: Vanliga användarekonton som saknar adminstratörsrättigheter. Endast utsedd IT-personal är medlem i "Domain Admins"

- Nätverksutdelningar (SMB Shares): För varje avdelning har NTFS-arv inaktiverats (disable inheritance - Remove all inherited permissions). Där endast respektive avdelningsgrupp har tilldelats Modify-rättigheter på sin egen mapp.

### 3.2 Lösenords- & kontoutlåsningspolicy (GPO - CIS Benchmarks)
Via Group Policy Management (Default Domain Policy) har följande säkerhetskrav tvingats igenom för samtliga användare.

- Lösenordslägnd          : Minst 14 tecken
- Maximal lösenordsålder  : Lösenord måste bytas efter 90 Dagar

#### Kontoutlåsning
- Utlåsningströskel      : 5 Misslyckade försök
- Utlåsningstid          : 15 Minuter
- Återställningsräknare  : 15 Minuter
- Adminstratörskonton utlåsnings är aktiverat

### Adminstratörkonto policy
Eftersom adminstratörkonton utgör en kritisk punkt så har vi infört en "Fine-Grained Password Policy". Denna policy konfigureras i Active Directory Adminstrative Centre och kopplats specifikt till gruppen (Domain Admins)

#### Policyn
- Minsta lösenordslängd   : 20 tecken
- Lösenordshistorik       : 24 tidigare lösenord sparas
- Maximal lösenordsålder  : 30 dagar
- Kontoutlåsning          : Efter 3 misslyckade inloggningsförsök


## 4. Sammanfattning av verifiering
Samtliga konfigurationer har verifierats praktist i servermiljön:
1. Nätverk & Portar: Kontrollerat med ss -tulpn och ufs status verbose på Linux servern
2. Filrättigheter & ACL: kontrollerat med ls -l, getfacl och praktiska åtkomsttester med användarkonton från respektive avdelning.
3. Backup & Integritet: Verifierat genom schemalagda backup, återställningstester samt hash-kontroll (sha256sum -c)
