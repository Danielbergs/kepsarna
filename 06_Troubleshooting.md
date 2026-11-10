# Systematisk felsökningslogg

## Systematisk Felsökningslogg & Metodik

**Projekt:** Skämt & Sido Transport AB
**Senast uppdaterad:** 2026-11-04  
**Ansvariga:** Blossom Davis

---

## 1. Felsökningsmetodik

När driftstörningar eller installationsfel uppstår tillämpas följande systematiska arbetsflöde:

1. **Verifiera symtom:** Identifiera exakt vad som inte fungerar (gissa inte).
2. **Logganalys:** Kontrollera system- och tjänsteloggar (`bash`).
Loggar att kolla: 

3. **Kontroller:**
   * **IP-address:** Kontrollera IP, route och länktillstånd (`bash`).
   * **Transport** Verifiera att tjänsten lyssnar på rätt port (`bash`).
   * **DNS** Testa namnuppslagning och applikationssvar (`bash`).
4. **Brandväggsanalys:** Verifiera att paket inte spärras i brandväggen (`bash`).
5. **Dokumentera & Åtgärda:** Implementera lösning, verifiera drift och dokumentera i denna logg.

* **Lösning:** Adderade regeln i UFW för lokala undernätet:

``` 

### Checklista

- [x] ifylld ruta
- [ ] inte ifylld ruta



