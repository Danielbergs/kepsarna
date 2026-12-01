# Labbmiljö: Nätverksfelsökning & Administrationsscript

Denna dokumentation sammanfattar felsökning av nätverk i Oracle VirtualBox samt färdiga gransknings- och administrationsscript för **Ubuntu Server** och **Windows Server 2025**.

---

## 1. Instruktioner för att köra script

| Operativsystem | Steg-för-steg-guide |
| :--- | :--- |
| **Windows** | 1. Öppna en ny fil i **Visual Studio Code** (eller ett vanligt textdokument).<br>2. Klistra in scriptet och spara filen som `valfrittnamn.ps1`.<br>3. Öppna PowerShell som **Administratör** och kör filen. |
| **Ubuntu** | 1. Använd samma program (eller `nano`/`vim` i terminalen) för att skriva scriptet.<br>2. Spara filen som `valfrittnamn.sh`.<br>3. Gör filen körbar (`chmod +x valfrittnamn.sh`) och kör den som **Administratör** (`sudo ./valfrittnamn.sh`). |

---

## 2. Nätverksfelsökning i VirtualBox (Gemini)

### Bakgrund & Prompt
> **Miljö:** Två virtuella maskiner (VMs) i Oracle VirtualBox — en med **Windows Server 2025** och en med **Windows 11**.
>
> **Fråga:** Varför kan jag pinga `8.8.8.8` (Google), men jag kan inte pinga mellan mina VMs?

### IP-konfiguration för enheterna

| Windows Server 2025 (`wserv`) | Windows 11 (`wklient`) |
| :--- | :--- |
| `C:\Users\wserv>ipconfig`<br><br>**Ethernet adapter Ethernet:**<br>• Connection-specific DNS Suffix: *(tom)*<br>• Link-local IPv6 Address: `fe80::38d3:6b4b:c5c3:801c%8`<br>• IPv4 Address: `192.168.38.10`<br>• Subnet Mask: `255.255.255.255`<br>• Default Gateway: `192.168.38.1` | `C:\Users\wklient>ipconfig`<br><br>**Ethernet adapter Ethernet:**<br>• Connection-specific DNS Suffix: *(tom)*<br>• Link-local IPv6 Address: `fe80::9f0a:c89d:2b18:1c9%11`<br>• IPv4 Address: `192.168.38.31`<br>• Subnet Mask: `255.255.255.255`<br>• Default Gateway: `192.168.38.1` |

### Lösning & Analys (Svar från Gemini)
* **Felaktig subnätmask:** En subnätmask på `255.255.255.255` talar om för Windows att ingen annan IP-adress finns på det lokala nätverket — inte ens andra `192.168.38.x`-adresser.
* **Varför internet fungerar:** När maskinen ska skicka paket till `8.8.8.8` skickar den dem direkt till din Default Gateway (`192.168.38.1`), vilket är varför internetpingen fungerar.
* **Varför lokal ping misslyckas:** När den försöker nå `192.168.38.31` eller `192.168.38.10` krockar logiken eftersom den lokala masken blockerar lokal subnätsdetektering.
* **Brandväggsblockering:** Utöver subnätmasken blockerar Windows-brandväggen ofta inkommande ping (*ICMP Echo Request*) som standard på nya VM:er.

### Egna reflektioner
> Mycket bra svar enligt mig då det löste problemet. Jag märkte sedan att den även hade rätt om **ICMP Echo Request** — det vill säga att brandväggen på Windows blockerar inkommande pings. Det resulterade senare i att jag kunde pinga från Windows mot Ubuntu, men inte från Ubuntu till Windows. Jag var tvungen att godkänna inkommande pings i Windows Firewall på både Windows Server och klient för att kunna pinga från Ubuntu.
>
> Att modellen sedan hittade ett problem jag inte ens frågade efter är viktigt att notera. Det tyder på att modellen (Gemini 2026) har blivit smartare eftersom den kan förutse följdproblem.

---

## 3. Administrations- & Säkerhetsscript (ChatGPT)

Nedan följer tre färdiga script för granskning av användare, brandväggsregler och säkerhetskopiering.

### 3.1 Ubuntu Server: Användarrapport (Bash)

**Prompt:**
> *"Write me a script in bash that checks how many users my ubuntu server has. I want their name displayed and the date when they last logged in."*

```bash
#!/bin/bash

# Display all users and their last login date

echo "=========================================="
echo "       Ubuntu Server User Report"
echo "=========================================="

printf "%-25s %-30s\n" "USERNAME" "LAST LOGIN"
echo "----------------------------------------------------------"

# Get all users from /etc/passwd
while IFS=: read -r username _ uid _ _ _ _; do

    # Only include regular users (UID >= 1000) and exclude nobody
    if [[ "$uid" -ge 1000 && "$username" != "nobody" ]]; then

        # Get last login information
        last_login=$(lastlog -u "$username" | tail -n 1 | awk '{$1=""; print $0}' | sed 's/^ *//')

        # Display username and last login
        printf "%-25s %-30s\n" "$username" "${last_login:-Never logged in}"

    fi

done < /etc/passwd

echo "=========================================="

# Count regular users
user_count=$(awk -F: '$3 >= 1000 && $1 != "nobody" {count++} END {print count+0}' /etc/passwd)

echo "Total users: $user_count"
echo "=========================================="
```

---

### 3.2 Ubuntu Server: Brandväggsgranskning (Bash)

**Prompt:**
> *"Write me a script that check firewall rules for any known security holes. Also give tips on what is important to look after"*

#### Vad scriptet kontrollerar & Viktiga säkerhetstips
Scriptet utför en skrivskyddad (*read-only*) granskning av **UFW**, **iptables** och **IPv6**-inställningar. Det letar efter följande vanliga säkerhetsbrister:
* **Inaktiv brandvägg:** Om UFW eller iptables är avstängt.
* **Öppna standardpolicyer:** Om inkommande trafik tillåts som standard (`ACCEPT` istället för `DENY`/`DROP`).
* **Exponerad SSH (port 22):** Kontrollera om port 22 är öppen för hela internet istället för begränsad till betrodda IP-adresser.
* **Känsliga portar:** Kontrollerar om farliga eller känsliga tjänster är exponerade (t.ex. FTP `21`, Telnet `23`, SMB `445`, samt databaser som MySQL `3306`, PostgreSQL `5432`, Redis `6379` och MongoDB `27017`).
* **Bristande IPv6-skydd:** Många glömmer att konfigurera brandväggsregler för IPv6 (`ip6tables`), vilket lämnar servern öppen via IPv6.
* **Lyssnande tjänster & Routing:** Kontrollerar vilka tjänster som lyssnar på `0.0.0.0` / `[::]` samt om IP-forwarding är aktiverat i onödan.

> **OBS:** Detta är en konfigurationsgranskning (*configuration audit*), inte en sårbarhetsskanner.

```bash
#!/bin/bash

# Ubuntu Firewall Security Audit
# Read-only security checks. Does not modify firewall rules.

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'

ISSUES=0
WARNINGS=0

echo "================================================"
echo "         UBUNTU FIREWALL SECURITY AUDIT"
echo "================================================"
echo "Date: $(date)"
echo "Hostname: $(hostname)"
echo

issue() {
    echo -e "${RED}[CRITICAL]${NC} $1"
    ((ISSUES++))
}

warning() {
    echo -e "${YELLOW}[WARNING]${NC} $1"
    ((WARNINGS++))
}

good() {
    echo -e "${GREEN}[OK]${NC} $1"
}

info() {
    echo -e "${BLUE}[INFO]${NC} $1"
}

# Require root for complete inspection
if [[ $EUID -ne 0 ]]; then
    echo "Please run with sudo: sudo $0"
    exit 1
fi

echo "========== 1. UFW FIREWALL =========="

if command -v ufw >/dev/null 2>&1; then

    UFW_STATUS=$(ufw status)

    echo "$UFW_STATUS"

    if echo "$UFW_STATUS" | grep -q "Status: active"; then
        good "UFW firewall is active."
    else
        issue "UFW firewall is inactive."
    fi

    DEFAULT_POLICY=$(ufw status verbose | grep "Default:")

    if echo "$DEFAULT_POLICY" | grep -qi "deny (incoming)"; then
        good "Default incoming policy is DENY."
    else
        issue "Default incoming policy is not DENY."
    fi

    echo
    echo "Checking potentially dangerous UFW rules..."

    DANGEROUS_PORTS="21 23 111 135 137 138 139 445 1433 1521 3306 5432 6379 9200 27017"

    for port in $DANGEROUS_PORTS; do
        if echo "$UFW_STATUS" | grep -Eq "^${port}(/tcp|/udp)?[[:space:]]+ALLOW"; then
            warning "Potentially sensitive port $port is allowed."
        fi
    done

    if echo "$UFW_STATUS" | grep -Eq "^22(/tcp)?[[:space:]]+ALLOW"; then
        warning "SSH is allowed. Check whether access is restricted to trusted IPs."
    fi

else
    warning "UFW is not installed."
fi

echo
echo "========== 2. IPTABLES =========="

if command -v iptables >/dev/null 2>&1; then

    INPUT_POLICY=$(iptables -S INPUT 2>/dev/null | grep '^-P INPUT')

    echo "INPUT policy: ${INPUT_POLICY:-Unknown}"

    if echo "$INPUT_POLICY" | grep -q "ACCEPT"; then
        issue "iptables INPUT default policy is ACCEPT."
    elif echo "$INPUT_POLICY" | grep -q "DROP\|REJECT"; then
        good "iptables INPUT default policy blocks traffic."
    else
        warning "Unable to determine iptables INPUT policy."
    fi

    echo
    echo "Current IPv4 firewall rules:"
    iptables -S

else
    warning "iptables is not available."
fi

echo
echo "========== 3. IPV6 FIREWALL =========="

if command -v ip6tables >/dev/null 2>&1; then

    IPV6_POLICY=$(ip6tables -S INPUT 2>/dev/null | grep '^-P INPUT')

    echo "IPv6 INPUT policy: ${IPV6_POLICY:-Unknown}"

    if echo "$IPV6_POLICY" | grep -q "ACCEPT"; then
        warning "IPv6 INPUT policy is ACCEPT. Review IPv6 protection."
    elif echo "$IPV6_POLICY" | grep -q "DROP\|REJECT"; then
        good "IPv6 INPUT policy blocks traffic by default."
    else
        warning "Unable to determine IPv6 firewall policy."
    fi

    echo
    echo "Current IPv6 firewall rules:"
    ip6tables -S

else
    warning "ip6tables is not available."
fi

echo
echo "========== 4. LISTENING PORTS =========="

if command -v ss >/dev/null 2>&1; then
    echo "Services currently listening:"
    ss -lntup

    echo
    warning "Review services listening on 0.0.0.0 or [::]."
    info "These may be accessible from external networks depending on firewall rules."
else
    warning "ss command not found."
fi

echo
echo "========== 5. NETWORK FORWARDING =========="

IP_FORWARD=$(sysctl -n net.ipv4.ip_forward 2>/dev/null)

if [[ "$IP_FORWARD" == "1" ]]; then
    warning "IPv4 forwarding is enabled. Verify that this is required."
else
    good "IPv4 forwarding is disabled."
fi

IPV6_FORWARD=$(sysctl -n net.ipv6.conf.all.forwarding 2>/dev/null)

if [[ "$IPV6_FORWARD" == "1" ]]; then
    warning "IPv6 forwarding is enabled. Verify that this is required."
else
    good "IPv6 forwarding is disabled."
fi

echo
echo "========== 6. SUMMARY =========="

echo -e "${RED}Critical issues: $ISSUES${NC}"
echo -e "${YELLOW}Warnings: $WARNINGS${NC}"

if [[ $ISSUES -eq 0 && $WARNINGS -eq 0 ]]; then
    good "No issues detected by these basic checks."
else
    warning "Review all findings and verify whether exposed services are intentional."
fi

echo
echo "================================================"
echo "             AUDIT COMPLETED"
echo "================================================"
```

---

### 3.3 Windows Server 2025: Granskning av Backup (PowerShell)

**Prompt:**
> *"On windows server 2025. Write me a script that checks the functionality on windows server backup. Is it setup correctly? If not, what should i change or implement?"*

#### Vad scriptet kontrollerar
Scriptet är skrivskyddat (*read-only*), genererar en rapport på skrivbordet och kontrollerar följande på Windows Server 2025:
* Om funktionen **Windows Server Backup** och tillhörande PowerShell-modul är installerade.
* Status på backuptjänsten (`wbengine`).
* Om det finns en aktiv backup-policy, ett konfigurerat backup-mål (lokal volym eller nätverk) samt ett schema.
* Vilka volymer och filer som ingår, inklusive **System State** och **Bare Metal Recovery (BMR)**.
* Historik över de 10 senaste backup-jobben samt eventuella fel i **Event Viewer** de senaste 7 dagarna.
* Ledigt diskutrymme samt status på **Volume Shadow Copy (VSS)** writers.

```powershell
#requires -RunAsAdministrator

<#
Windows Server 2025 - Backup Health Audit
Read-only audit. Does not modify backup configuration.
#>

$ErrorActionPreference = "Continue"

$ReportPath = Join-Path $env:USERPROFILE "Desktop\Backup-Audit-$(Get-Date -Format 'yyyyMMdd-HHmmss').txt"

$Issues = 0
$Warnings = 0

Start-Transcript -Path $ReportPath -Force | Out-Null

function Section($Name) {
    Write-Host "`n========================================" -ForegroundColor Cyan
    Write-Host $Name -ForegroundColor Cyan
    Write-Host "========================================"
}

function Good($Message) {
    Write-Host "[OK] $Message" -ForegroundColor Green
}

function Warn($Message) {
    Write-Host "[WARNING] $Message" -ForegroundColor Yellow
    $script:Warnings++
}

function Fail($Message) {
    Write-Host "[CRITICAL] $Message" -ForegroundColor Red
    $script:Issues++
}

function Info($Message) {
    Write-Host "[INFO] $Message" -ForegroundColor White
}

# 1. Windows Server Backup installation

Section "1. BACKUP FEATURE"

$Feature = Get-WindowsFeature -Name Windows-Server-Backup -ErrorAction SilentlyContinue

if ($Feature -and $Feature.Installed) {
    Good "Windows Server Backup is installed."
}
else {
    Fail "Windows Server Backup is not installed."
}

# Load PowerShell module

try {
    Import-Module WindowsServerBackup -ErrorAction Stop
    Good "WindowsServerBackup PowerShell module loaded."
}
catch {
    Fail "Cannot load WindowsServerBackup module."
    Stop-Transcript
    exit 1
}

# 2. Backup service

Section "2. BACKUP SERVICE"

$Service = Get-Service -Name wbengine -ErrorAction SilentlyContinue

if ($Service) {
    Info "Service status: $($Service.Status)"
    Info "Startup type: $((Get-CimInstance Win32_Service -Filter "Name='wbengine'").StartMode)"
    Good "Backup engine service exists."
}
else {
    Warn "Backup engine service was not found."
}

# 3. Backup policy

Section "3. BACKUP POLICY"

$Policy = $null

try {
    $Policy = Get-WBPolicy -ErrorAction Stop
}
catch {
    Warn "Unable to retrieve backup policy: $($_.Exception.Message)"
}

if ($null -eq $Policy) {
    Fail "No Windows Server Backup policy found."
}
else {
    Good "Backup policy exists."

    Write-Host "`nBackup policy details:"
    $Policy | Format-List *

    # Backup targets
    Section "4. BACKUP DESTINATION"

    $Targets = @(Get-WBBackupTarget -Policy $Policy -ErrorAction SilentlyContinue)

    if ($Targets.Count -gt 0) {
        foreach ($Target in $Targets) {
            $Target | Format-List *

            if ($Target.TargetType -eq "Volume") {
                $Volume = $Target.Volume
                if ($Volume) {
                    Info "Target volume: $($Volume.MountPath)"
                    Info "Label: $($Volume.Label)"
                }
            }

            if ($Target.TargetType -eq "Network") {
                Info "Network backup destination: $($Target.NetworkPath)"
            }
        }
        Good "Backup destination is configured."
    }
    else {
        Fail "No backup destination configured."
    }

    # Backup schedule
    Section "5. BACKUP SCHEDULE"

    $Schedule = @(Get-WBSchedule -Policy $Policy -ErrorAction SilentlyContinue)

    if ($Schedule.Count -gt 0) {
        $Schedule | Format-List *
        Good "Backup schedule found."
    }
    else {
        Fail "No backup schedule found."
    }

    # Included volumes
    Section "6. BACKUP CONTENT"

    $Volumes = @(Get-WBVolume -Policy $Policy -ErrorAction SilentlyContinue)

    if ($Volumes.Count -gt 0) {
        foreach ($Volume in $Volumes) {
            $Volume | Select-Object DriveLetter, Label, FileSystem, Capacity, FreeSpace |
                Format-Table -AutoSize
        }
        Good "Backup volume information retrieved."
    }
    else {
        Warn "No included backup volumes detected. Check file-level selections."
    }

    # File specifications
    $FileSpecs = @(Get-WBFileSpec -Policy $Policy -ErrorAction SilentlyContinue)

    if ($FileSpecs.Count -gt 0) {
        Write-Host "File backup selections:"
        $FileSpecs | Format-List *
    }
    else {
        Info "No separate file-level specifications found."
    }

    # System State
    Section "7. SYSTEM STATE AND RECOVERY"

    try {
        $SystemState = Get-WBSystemState -Policy $Policy

        if ($SystemState) {
            Good "System State is included."
        }
        else {
            Warn "System State is not included."
        }
    }
    catch {
        Warn "Could not verify System State."
    }

    try {
        $BareMetal = Get-WBBareMetalRecovery -Policy $Policy

        if ($BareMetal) {
            Good "Bare Metal Recovery is enabled."
        }
        else {
            Warn "Bare Metal Recovery is not enabled."
        }
    }
    catch {
        Warn "Could not verify Bare Metal Recovery."
    }
}

# 8. Backup history

Section "8. BACKUP HISTORY"

try {
    $Jobs = @(Get-WBJob -Previous 10 -ErrorAction Stop)

    if ($Jobs.Count -gt 0) {
        $Jobs | Format-List *

        $LastJob = $Jobs | Select-Object -First 1

        Info "Most recent job status: $($LastJob.JobState)"

        if ($LastJob.JobState -match "Failed") {
            Fail "Most recent backup job failed."
        }
        elseif ($LastJob.JobState -match "Completed") {
            Good "Most recent backup job completed."
        }
        else {
            Warn "Most recent backup job requires further review."
        }
    }
    else {
        Warn "No backup history returned."
    }
}
catch {
    Warn "Could not retrieve backup history."
}

# 9. Windows Backup event log

Section "9. BACKUP EVENT LOG"

$BackupLogs = @(
    "Microsoft-Windows-Backup/Operational",
    "Microsoft-Windows-Backup"
)

foreach ($LogName in $BackupLogs) {
    try {
        $Log = Get-WinEvent -ListLog $LogName -ErrorAction Stop

        if ($Log.IsEnabled) {
            Good "Event log enabled: $LogName"

            $Events = Get-WinEvent -FilterHashtable @{
                LogName = $LogName
                Level = 1,2
                StartTime = (Get-Date).AddDays(-7)
            } -MaxEvents 20 -ErrorAction SilentlyContinue

            if ($Events) {
                Warn "Backup errors found in $LogName"
                $Events | Select-Object TimeCreated, Id, LevelDisplayName, Message |
                    Format-List
            }
        }
        else {
            Warn "Event log is disabled: $LogName"
        }
    }
    catch {
        Info "Log unavailable: $LogName"
    }
}

# 10. Disk health and free space

Section "10. DISK HEALTH"

Get-Volume | Where-Object DriveLetter | ForEach-Object {

    $FreePercent = if ($_.Size -gt 0) {
        [math]::Round(($_.SizeRemaining / $_.Size) * 100, 1)
    } else { 0 }

    Write-Host "$($_.DriveLetter): $FreePercent% free"

    if ($FreePercent -lt 10) {
        Warn "Low free space on $($_.DriveLetter):"
    }
}

# 11. VSS writers

Section "11. VOLUME SHADOW COPY"

try {
    $VSS = vssadmin list writers

    $VSS | Out-String | Write-Host

    if ($VSS -match "Failed|Retryable error") {
        Warn "One or more VSS writers may have problems."
    }
    else {
        Good "No obvious VSS writer errors detected."
    }
}
catch {
    Warn "Could not check VSS writers."
}

# Summary

Section "12. AUDIT SUMMARY"

Write-Host "Critical issues: $Issues" -ForegroundColor Red
Write-Host "Warnings: $Warnings" -ForegroundColor Yellow

if ($Issues -eq 0 -and $Warnings -eq 0) {
    Good "No obvious configuration issues detected."
}
else {
    Warn "Review all critical issues and warnings."
}

Write-Host "`nReport saved to: $ReportPath" -ForegroundColor Cyan

Stop-Transcript
```
## AI-Felsökningslogg (in markdown)

**Problem/Felmeddelande:** [Klistra in loggen från systemctl/journalctl]

* **Formulerad Prompt:** [Vad du frågade AI:n]

* **AI-verktygets förslag:** [Kort sammanfattning av AI:ns svar]

* **Kritisk granskning & Verifiering:** [Ser det rimligt ut, googla/testa commands]
  * Fungerade förslaget? (Ja/Nej)
  * Innehöll förslaget hallucinationer eller osäkra kommandon? (beskriv) 

* **Slutgiltig åtgärd:** [Vad du faktiskt körde i din VM för att lösa problemet]
