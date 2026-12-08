# 🔍 Scheda 01: Anatomia degli Header SMTP & Autenticazione (SPF, DKIM, DMARC)

> Gli header sono la "scatola nera" di un'email: registrano ogni singolo server attraversato dal messaggio dal momento in cui è stato spedito fino alla casella del destinatario.

---

## 1. Come Leggere la Catena `Received:` (Dal Basso Verso l'Alto!)

Ogni server di posta che tocca un'email aggiunge una riga `Received: from ... by ...` **in cima** al file. Di conseguenza:
* **La riga più in alto** è il tuo server aziendale che ha ricevuto l'email per ultimo.
* **La riga più in basso** è il **primo server reale** da cui è partita l'email (il punto più vicino all'attaccante).

### Schema Visivo del Percorso SMTP

```mermaid
flowchart BT
    S1["1. Server Mittente Reale (Riga Received più in basso - IP Attaccante)"] --> S2["2. Relay Intermedio / Mail Server Uscente"]
    S2 --> S3["3. Email Security Gateway Aziendale (Verifica SPF / DKIM / DMARC)"]
    S3 --> S4["4. Casella Posta Dipendente (Riga Received più in alto)"]
```

---

## 2. I Campi Critici da Confrontare Subito

| Campo Header | Cosa Rappresenta | Segnale d'Allarme (Red Flag) |
| :--- | :--- | :--- |
| **`From:`** | Il mittente mostrato al dipendente su Outlook/Gmail (facilmente falsificabile). | Nome noto (es. *"Amministratore Delegato"*) ma indirizzo esterno sospetto (`ceo.azienda@gmail.com`). |
| **`Return-Path:`** | L'indirizzo tecnico reale usato per ricevere notifiche di mancata consegna (*bounce*). | Dominio completamente diverso da quello dichiarato nel campo `From:`. |
| **`Reply-To:`** | L'indirizzo a cui verrà inviata la risposta se il dipendente clicca su "Rispondi". | Presente e diverso dal `From:` (tecnica classica nelle frodi **BEC / CEO Fraud**). |
| **`Message-ID:`** | Codice univoco assegnato dal server che ha generato l'email. | Il dominio dopo la `@` nel `Message-ID` non coincide con l'infrastruttura del mittente legittimo. |
| **`X-Originating-IP:`** | L'indirizzo IP reale del client che ha inviato il messaggio (se presente). | IP geolocalizzato in un paese anomalo o segnalato su **AbuseIPDB**. |

---

## 3. Interpretare `Authentication-Results` (SPF, DKIM e DMARC)

Nel blocco `Authentication-Results:` inserito dal gateway aziendale trovi l'esito dei 3 controlli crittografici standard:

1. **SPF (*Sender Policy Framework*):** verifica se l'IP del server che ha spedito l'email è elencato nel record DNS `TXT` del dominio mittente (`spf=pass` vs `spf=fail` / `softfail`).
2. **DKIM (*DomainKeys Identified Mail*):** verifica la firma crittografica allegata all'email garantendo che il contenuto e l'oggetto non siano stati alterati durante il transito (`dkim=pass` vs `dkim=fail`).
3. **DMARC:** verifica l'**allineamento** (il dominio autenticato da SPF/DKIM deve coincidere con il dominio visibile nel campo `From:`) e applica la policy scelta dal proprietario del dominio (`p=none`, `p=quarantine`, `p=reject`).

---

## 4. Ispezione Rapida da Terminale Linux (Comandi Reali SOC)

Quando hai un file `sospetta.eml` su una macchina di analisi Linux, puoi estrarre subito gli elementi chiave senza aprire nulla graficamente:

```bash
# 1. Estrae la catena dei server attraversati (leggere dall'ultima riga risalendo!)
grep -E "^Received:" sospetta.eml

# 2. Confronta mittente visibile, indirizzo tecnico di ritorno e risposta
grep -Ei "^(From|Return-Path|Reply-To|Subject|Date|Message-ID):" sospetta.eml

# 3. Controlla gli esiti di SPF, DKIM e DMARC
grep -Ei "^Authentication-Results:" -A 4 sospetta.eml

# 4. Verifica dal vivo i record DNS SPF e DMARC del dominio mittente
dig +short TXT esempio-mittente.it
dig +short TXT _dmarc.esempio-mittente.it
```

---

[⬅️ Torna all'Indice Principale (README.md)](README.md) | [Vai alla Scheda 02: Analisi Contenuto, Link e Allegati ➡️](02-analisi-contenuto-url-allegati.md)
