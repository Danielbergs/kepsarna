# Systematisk felsökningslogg

---
**Projekt:** Skämt & Sido Transport AB   
**Senast uppdaterad:** 2026-11-13  
**Ansvariga:** Blossom Davis

---

## 1. Felsökningsmetodik

När driftstörningar eller installationsfel uppstår tillämpas följande systematiska arbetsflöde:

1. **Verifiera symtom:** Identifiera exakt vad som inte fungerar (gissa inte). Formulera problemet i en mening.
2. **Logganalys:** Kontrollera system- och tjänsteloggar.

**Loggar att kolla:**
**Windows** - Win + R --> eventvwr.msc
Du hittar system, program, säkerhet och konfigurationer.

**Linux** - systemd men även /var/log/
Kommandot `journalctl -xe` eller `journalctl -p err` visar de senaste felen.  

3. **Kontroller:**
   * **IP-address:** Kontrollera IP, route och länktillstånd.
   * **Transport** Verifiera att tjänsten lyssnar på rätt port.
   * **DNS** Testa namnuppslagning och applikationssvar.

4. **Brandväggsanalys:** Verifiera att paket inte spärras i brandväggen.

5. **Felsökning med hjälp av AI:**

6. **Dokumentera & Åtgärda:** Implementera lösning, verifiera drift och dokumentera.

### Checklista

- [x] ifylld ruta
- [ ] inte ifylld ruta



