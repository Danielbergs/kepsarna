# Systematisk felsökningslogg

**Projekt:** Skämt & Sido Transport AB  
**Senast uppdaterad:** 2026-11-17  
**Ansvariga:** Blossom Davis

## Felsökningsmetodik

När driftstörningar eller installationsfel uppstår tillämpas följande systematiska arbetsflöde:

1. **Verifiera symtom:** Identifiera exakt vad som inte fungerar (gissa inte). Formulera problemet i en mening.
2. **Logganalys:** Kontrollera system- och tjänsteloggar.

**Loggar att kolla:**

**Windows** - Win + R --> `eventvwr.msc`  
Du hittar system, program, säkerhet och konfigurationer.

**Linux** - systemd men även /var/log/  
Kommandot `journalctl -xe` eller `journalctl -p err` visar de senaste felen.  

3. **Kontroller:**
   * **IP-address:** Kontrollera IP, route och länktillstånd.
   * **Transport:** Verifiera att tjänsten lyssnar på rätt port.
   * **DNS:** Testa namnuppslagning och applikationssvar.

4. **Brandväggsanalys:** Verifiera att paket inte spärras i brandväggen.

5. **Dokumentera & Åtgärda:** Implementera lösning, verifiera drift och dokumentera. 

---

### Felsökning med hjälp av AI

Checklista för en bra prompt:

- [ ] Tydliga instruktioner ("ge mig en lista")
- [ ] Kontext ("Du är en..." eller "jag är en student inom ... förklara" och vilken miljö tex OS)
- [ ] Loggutdrag (bild eller skriv det exakta felmeddelande)
- [ ] Anonymisera eller ta bort känsliga uppgifter (ip-adress, server-namn, lösenord mm)

**Exempel:** `"Agera som en senior XXX. Analysera följande felmeddelande, lista och motivera de tre mest sannolika orsakerna och ge kommandon för att verifiera respektive orsak."` + en beskrivande bild.
