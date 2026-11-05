## Skämt & Sido AB Transport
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