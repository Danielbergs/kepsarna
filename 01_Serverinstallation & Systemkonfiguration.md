# Innehåll: Hårdvara, nätverk, servers, klienter


**Projekt:** Skämt & Sido Transport AB  

**Senast uppdaterad:**  2026-10-21

**Ansvarig tekniker:** Daniel

---

## 1. Inventering av servrar och klienter
### I detta avsnitt dokumenterar projektets servrar och klienter. Inventeringen uppdateras löpande under projektets gång och när infrastrukturen byggs ut.

| ID | Komponentnamn | Roll / Tjänst | OS / Mjukvara | IP-adress | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SRV-01 | [Srv-01-Lnx] | Webbserver och fildelning | Ubuntu 25.04, Nginx, Samba | [192.168.50.50] | I drift i labbmiljön |
| SRV-02 | [Srv-02-Win] | Domänkontrollant, AD DS och DNS | Windows Server 2025 Standard Evaluation (Desktop Experience) | [192.168.50.100] | I drift i labbmiljön |
| CLI-01 | [CLI-01-Win] | Test av webbserver | Windows | [192.168.50.24] | Används för test |

---

## 2. Installation

### 2.1 SRV-01 - Linux Server
En virtuell maskin skapades i Oracle VirtualBox och Ubuntu 25.04 Desktop installerades. Därefter installerades Nginx för att driftsätta en webbsida och Samba för att möjliggöra fildelning.

### 2.2 SRV-02 - Windows Server
Windows Server 2025 Standard Evaluation installerades i Oracle VirtualBox med Desktop Experience och UEFI aktiverat. Servern ska konfigureras med AD DS och DNS för central hantering av användare och identiteter.


### 2.3 CLI-01 - Windows-klient
En virtuell maskin med Windows 11 installerades i Oracle VirtualBox för att simulera en klientdator. Klienten anslöts till samma NAT Network som Linux-servern för att testa kommunikationen mellan enheterna.

Testerna omfattar bland annat åtkomst till webbsidan som driftsatts med Nginx samt fildelning via Samba.

---

## 3. Systemkonfiguration

### 3.1 Nginx - Webbserver
Nginx installerades på Ubuntu-servern SRV-01 för att kunna driftsätta en webbsida. Webbsidan skapades genom att redigera Nginx standardfil för HTML med följande kommando: sudo nano /var/www/html/index.nginx-debian.html


### 3.2 Samba - Fildelning 
Samba installerades på Ubuntu-servern SRV-01 för att möjliggöra fildelning mellan Linux och Windows. Katalogen /srv/samba/share skapades som grund för den delade lagringsytan. Den fortsatta konfigurationen av delade mappar, användargrupper och behörigheter dokumenteras i del 02.
Tjänstens status kontrollerades med systemctl status smbd. Resultatet visade att Samba-tjänsten var aktiv och körde: 

![Samba Status](Bilder/Sambakonfiguration.png)

### 3.3 Active Directory Domain Services (AD DS)
Active Directory Domain Services installerades och domänen chaslab.local skapades för central hantering av användare och datorer. Domänen verifierades via verktyget Active Directory Users and Computers.

![Active Directory Users and Computers](Bilder/ServerManagersrv02.png)


---

## 4. Nätverk & Topologi

### 4.1 Nätverkskonfiguration 
Projektets virtuella servrar och klienter ansluts till samma NAT Network i Oracle VirtualBox för att möjliggöra kommunikation mellan enheterna. Nätverket används för att testa och verifiera funktionaliteten hos projektets olika tjänster.

När nya virtuella maskiner tillkommer ansluts de till samma nätverk, såvida projektets krav inte kräver en annan nätverkslösning.

### 4.2 Verifiering
Kommunikationen mellan Linux-servern SRV-01 och Windows-klienten CLI-01 har verifierats genom att öppna webbserverns webbsida från klienten. Testet lyckades:

![Hemsida-Nginx](Bilder/Hemsida%20&%20Server%20nano.png)

---

## 5. Redundans & Tillgänglighet

- RAID-konfiguration: Ingen RAID-konfiguration har gjorts. Servern körs som en virtuell maskin i VirtualBox.

- Redundans: Ingen serverredundans har konfigurerats.

- Tillgänglighet: Om den virtuella maskinen eller värddatorn slutar fungera blir tjänsterna på servern otillgängliga.



