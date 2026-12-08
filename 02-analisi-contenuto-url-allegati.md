# 🕵️ Scheda 02: Analisi della Forma, Link & Allegati Sospetti

> Anche quando un'email supera SPF e DKIM (ad esempio perché proviene da un account legittimo compromesso o da un dominio sosia registrato dall'attaccante), l'analisi della **forma del messaggio**, dei **link** e degli **allegati** rivela quasi sempre l'inganno.

---

## 1. Analisi della Forma e del Social Engineering (Come è Scritta?)

Gli attaccanti moderni usano l'intelligenza artificiale per scrivere email in italiano perfetto, ma ricorrono quasi sempre alle stesse **leve psicologiche** per spingere la vittima ad agire senza riflettere:

* **Urgenza Artificiale e Scadenze Imminenti:** *"Il tuo account verrà sospeso entro 2 ore"*, *"Fattura scaduta: evita azioni legali"*, *"Documento riservato da firmare subito"*.
* **Autorità e Gerarchia (*BEC / CEO Fraud*):** email apparentemente inviate dal CEO o dal Direttore Finanziario (spesso con la dicitura *"Inviato dal mio iPhone"*) che chiedono un **bonifico urgente e riservato**, il cambio IBAN di un fornitore o l'acquisto di codici/gift card.
* **Saluti Generici vs Dati Contestuali:** saluti impersonali (*"Gentile Cliente"* / *"Caro Utente"*) in comunicazioni che dovrebbero provenire dalla propria banca o dal reparto IT interno.
* **Domini Sosia (*Typosquatting* e *Homograph / Punycode*):** sostituzione di lettere simili per ingannare l'occhio umano (es. `rnicrosoft.com` con `r`+`n` al posto di `m`, oppure caratteri cirillici codificati in **Punycode** `xn--...`).

---

## 2. Analisi dei Link e del Quishing (QR Code Phishing)

**Regola operativa:** non cliccare mai su un link sospetto dal tuo browser aziendale e non incollarlo mai "vivo" nei ticket (potresti farlo cliccare per sbaglio a un collega!). Usa sempre il **Defanging** (`http` → `hxxp`, `.` → `[.]`).

1. **Discrepanza Testo vs Destinazione Reale (`href`):** nel codice HTML dell'email il testo visibile dice `https://banca.it`, ma il tag `<a href="...">` punta a `hxxps://login-verifica-sicurezza[.]xyz/auth`.
2. **Abuso di Servizi Legittimi e Redirect:** link ospitati su domini puliti (SharePoint, Google Forms, Canva, SendGrid) che contengono un secondo pulsante o un redirect verso la pagina di *Credential Harvesting* (furto password).
3. **Quishing (QR Code Phishing):** l'email non contiene link testuali (per aggirare i filtri antispam), ma un'immagine con un **QR Code** che invita a inquadrarlo con lo smartphone aziendale — portando la vittima fuori dal perimetro protetto dal proxy/EDR aziendale.

---

## 3. Analisi Sicura degli Allegati Sospetti (Statica & Dinamica)

### Tipologie di Allegati ad Alto Rischio in Ambito Enterprise
* **HTML Smuggling (`.html` / `.htm`):** allegati che sembrano ricevute o documenti, ma contengono JavaScript offuscato che ricostruisce un malware direttamente nel browser dell'utente.
* **Archivi e Immagini Disco (`.zip`, `.rar`, `.7z`, `.iso`, `.img`):** usati per nascondere eseguibili (`.exe`), script (`.vbs`, `.js`, `.ps1`) o collegamenti malevoli (`.lnk`).
* **Documenti Office con Macro o Template Remoti (`.docm`, `.xlsm`, `.one`):** attivano macro VBA o scaricano payload esterni all'apertura.
* **Doppie Estensioni Ingannevoli:** `Fattura_2026_09.pdf.exe` (su Windows con estensioni nascoste appare come un normale PDF).

### Procedura Pratica dell'Analista (Dal Controllo Statico alla Sandbox)

```bash
# 1. Calcola l'impronta SHA-256 dell'allegato (per cercarlo su VirusTotal SENZA caricare il file!)
sha256sum allegato_sospetto.bin

# 2. Verifica il VERO tipo di file leggendo i Magic Bytes (ignora l'estensione del nome!)
file allegato_sospetto.bin

# 3. Estrae stringhe leggibili (URL, IP, comandi PowerShell) dal file senza eseguirlo
strings -n 6 allegato_sospetto.bin | grep -Ei "http|powershell|cmd|exe|eval"

# 4. Ispeziona i metadati nascosti (autore, software usato, data creazione)
exiftool allegato_sospetto.bin
```

* **⚠️ Regola di Riservatezza Enterprise:** non caricare **mai** allegati aziendali, contratti o email interne su servizi pubblici come VirusTotal o Any.Run (chiunque ha una licenza enterprise su quelle piattaforme può scaricare i file caricati!). Carica solo l'**hash SHA-256** oppure usa una **Sandbox interna privata** (es. Cuckoo / CAPE / Microsoft Defender Sandbox).

---

[⬅️ Torna alla Scheda 01: Header SMTP e SPF/DKIM/DMARC](01-analisi-header-autenticazione.md) | [🏠 Indice](README.md) | [Vai alla Scheda 03: Tools Enterprise e Contenimento SOC ➡️](03-tools-enterprise-risposta-soc.md)
