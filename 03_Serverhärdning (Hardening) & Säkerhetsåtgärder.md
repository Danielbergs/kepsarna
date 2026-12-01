## Skämt & Sido Transport AB
**Innehåll:** Rutiner och konfigurationer för säkerhetskopiering & verifiering   
**Målmiljö:** Serverhärdning & säkerhetsåtgärder
**Senast verifierad:** 2026-10-26  
**Ansvarig tekniker:** Oscar Wallin  


---

## 1. Syfte och Mål
Detta dokument beskriver praktiska systemkonfigurationen och de säkerhetsåtgärder (hardening) som implementeras på servrarna för SST "Skämt & Sido Transport AB". Arbetet omfattar två serversystem, en Linux-baserad server som agerar som fil/webbserver och en Windows Server utrustad med Active Directory, för att säkerställa spårbarhet på nätverks- och säkerhetskonfigurationer i enlighet med företagets krav på driftdokumentation.

### 1.1 Syftet med serverhärdning (Hardening)
Syftet med serverhärdning i detta projekt är att lära sig hur härdning fungerar och hur man sätter upp IT-infrastrukturen så att den håller branschstandarden genom att minimera systemens attackyta, infrastrukturen är robust, säker & motståndskraftig. Detta görs genom att implementera proaktiva säkerhetsåtgärder så att vi uppnår följande punkter.
- Principen aom minsta möjliga privilegium (PoLP): Genom uppsättnng av filrättigheter i Linux (SetGID, ACL) och avdelsningsanpassad behörighetsstyrning i Windows Server. Detta säkerställer vi genom att användare i varde avdelning har endast tillgång till exakt den data och de systemresurser de behöver för arbetsuppgifter.
- Dataintegritet och avdelningsisolering: Genom att separera avdelningarnas ytor skyddas företagets information mellan avdelningarna Lagerarbetare kan inte gå in och kolla på exempelvis Ekonomi eller Ledning. Detta fungerar även som skydd mot obehörig åtkomst ifall något intrång kommer in i en avdelning isoleras den till den avdelningen eller oavsikligt modifiering eller radering av filer sedan är en säkerhetspunkt även skyddat via "Sticky bit".
- Minimerad attackyta & skydd mot intrång: Härdningsriktlinjerna baserade på branschstandarden (CIS Benchmarks) via Group Policy Objects (GPO), förhindrar vi vanliga angreppsmetoder exempelvis "brute-force och password spraying" via strikta krav på lösenordskomplexitet, ålder och kontoutlåsning vid misslyckade försök.

## 2. Härdning av Linux-server (Ubuntu)

### 2.1 System- och kärnhärdning utifrån (CIS Benchmark 1.1.1)
För att minska serverns attackyta har vi blockerat och inaktiverat moduler i linux-kärnan via /etc/modprobe.d/disable-filesystems.conf, genom att dirigera laddningen till /bin/false.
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
För att förhindra obehörig fjärråtkomst och brute-force-attacker har SSH-servern konfigurerats enligt följande.

- PermitRootLogin no - Direkt inloggning som root är förbjuden, administratörer loggar in med personliga konton och använder "sudo" då inget fel ska kunna göras lätt
- MaxAuthTries 3 - Begränsar antalet misslyckade inloggningsförsök per anslutning till 3
- PasswordAuthentication yes - (egentligen kan man skriva "no"  # Används när SSH-nycklar har konfigurerats)
- Filbehörigheter: ~/.ssh är låst till 700 (drwx-------) och ~/.ssh/authorized_keys till 600 (-rw-------)

### 2.4 Konto-, Lösenords- & filsystemssäkerhet

Vi har satt en lösenordspolicy enligt CIS Benchmark enligt följande för att hålla en bra branschstandard.
[
PASS_MAX_DAYS   90
PASS_MIN_DAYS   7
PASS_WARN_AGE   14
]

Sedan har vi satt att känsliga systemfiler såsom /etc/shadow har säkrats med ägarskapet root:root och rättigheter 600 så att inga vanliga användare kan läsa lösenordshashar

För att automatisera säkerhetsuppdateringar installerades paketet unattended-upgrades och aktiverades för att automatiskt installera säkerhetspatchar.

Kontroll av SUID/SGID har systemet genomsökts efter obehöriga användare som kan köra root, via "sudo find / -type f -perm -4000"

### 2.5 Behörighetsstruktur och samba-utdelning
På Linux-servern har avdelningsgrupper (IT, Ekonomi, Ledning, Lager, Konsulter) skapats och kopplats till en isolerad mappstruktur under (/srv/samba/share/sst)

| Mapp/sökväg | Ägare:Grupp | Rättigheter | Teknisk Funktion |
| :--- | :--- | :--- | :--- |
| /srv/samba/share/sst | root:root | 755 | Tillåter användare att lista och passera rotmappen men hindrar ändringar direkt i root |
| /srv/samba/share/sst/<Avdelning> | root:<Avdelning> | 2770 (SetGID) | SetGID tvingar alla nya filer/mappar att ärva avdelningens gruppägarskap. Övriga nekas åtkomst |
| /srv/samba/share/sst/Gemensam | root:root | 1777 (sticky bit) | Sticky bit gör att alla kan skapa filer, men endast filens ägare (eller root) kan radera/döpa om egna filer. |
| /srv/samba/share/backups | backupuser:backupuser | 700 | Dedikerad, isolerad lagringsyta för backupsystemen via Windows Server Backup via ett systemkonto utan skaltillgång (/sbin/nologin) |

- Administrativ åtkomst via ACL:gruppen IT har tilldelats (rwx) rättigheter över hela systemet /srv/samba/share/sst/ med hjälp av setfacl -R -m g:IT:rwx och setfacl -R -d -m g:IT:rwx. Detta gör att IT får full administrativ åtkomst utan att ändra avdelningens ordinare gruppägare under drift.

- Samba-Konfiguration (/etc/samba/smb.conf): gästinloggning är helt avstängd och samba tvingar fram restriktiva fil- och mappmasker

[
guest ok = no
create mask = 0660
directory mask = 2770
]

### Säkerhetsgranskning (Lynis)
Servern har granskats med verktyget Lynis via kommandot, sudo lynis audit system. För att identifiera avvikelser mot branschstandard samt verifiera effekten av genomförda härdningsåtgärder.

## 3 Härdning av Windows Server (Active Directory)

### 3.1 Struktur av delegering (OU & AD-grupper)
Active Directory är tjänst i Windows Server som strukturerat bygger upp organisationsenheter för varje avdelning (IT, Ekonomi, Ledning, Lager, Konsulter). Uppdelade i under organisationsenheter för användare och datorer, samt en dedikerad OU för säkerhetsgrupper.

- Principen om minsta privilegium: Vanliga användarkonton som saknar administratörsrättigheter. Endast utsedd IT-personal är medlem i "Domain Admins"

- Nätverksutdelningar (SMB Shares): För varje avdelning har NTFS-arv inaktiverats (disable inheritance - Remove all inherited permissions). Där endast respektive avdelningsgrupp har tilldelats Modify-rättigheter på sin egen mapp.

### 3.2 Lösenords- & kontoutlåsningspolicy (GPO - CIS Benchmarks)
Via Group Policy Management (Default Domain Policy) har följande säkerhetskrav tvingats igenom för samtliga användare.

- Lösenordslängd          : Minst 14 tecken
- Maximal lösenordsålder  : Lösenord måste bytas efter 90 dagar

#### Kontoutlåsning
- Utlåsningströskel      : 5 misslyckade försök
- Utlåsningstid          : 15 minuter
- Återställningsräknare  : 15 minuter
- administratörskonton utlåsnings är aktiverat

### administratörkonto policy
Eftersom administratörkonton utgör en kritisk punkt så har vi infört en "Fine-Grained Password Policy". Denna policy konfigureras i Active Directory Administrative Center och kopplats specifikt till gruppen (Domain Admins)

#### Policyn
- Minsta lösenordslängd   : 20 tecken
- Lösenordshistorik       : 24 tidigare lösenord sparas
- Maximal lösenordsålder  : 30 dagar
- Kontoutlåsning          : Efter 3 misslyckade inloggningsförsök


## 4. Sammanfattning av verifiering
Samtliga konfigurationer har verifierats praktiskt i servermiljön:
1. Nätverk & Portar: Kontrollerat med ss -tulpn och ufw status verbose på Linux-servern
2. Filrättigheter & ACL: kontrollerat med ls -l, getfacl och praktiska åtkomsttester med användarkonton från respektive avdelning.
3. Backup & Integritet: Verifierat genom schemalagda backups, återställningstester samt hash-kontroll (sha256sum -c)
