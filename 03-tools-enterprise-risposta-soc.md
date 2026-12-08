# 🧰 Scheda 03: Tools Enterprise & Procedura di Contenimento SOC

> Una volta stabilito che un'email è malevola (*True Positive*), il lavoro dell'analista non finisce sul singolo pc: bisogna **misurare l'estensione della campagna su tutta l'azienda**, rimuovere le email dalle altre caselle, bloccare gli IOC sul perimetro e proteggere gli utenti che hanno interagito.

---

## 1. Stack di Tools Utilizzati dai Professionisti Enterprise

| Categoria | Tools Enterprise & Open-Source | A Cosa Servono nel Flusso Operativo |
| :--- | :--- | :--- |
| **Analisi Header & DNS** | **Microsoft Message Header Analyzer**, **MXToolbox**, `dig` | Ricostruire i tempi di transito tra i server SMTP, verificare SPF/DKIM/DMARC e controllare eventuali blacklist. |
| **Triage Email Completo** | **PhishTool**, **Sublime Security**, **Thunderbird** (vista sorgente) | Estrarre automaticamente header, URL, allegati, hash e visualizzare il codice HTML in ambiente isolato. |
| **Decodifica & De-offuscamento** | **CyberChef** (*"The Cyber Swiss Army Knife"*) | Decodificare stringhe Base64, URL encoding, link Proofpoint/SafeLinks e script JavaScript/PowerShell offuscati. |
| **Reputazione IOC & OSINT** | **VirusTotal**, **AbuseIPDB**, **URLscan.io**, **Talos Intelligence** | Verificare la reputazione di hash SHA-256, IP sorgente e domini, e vedere lo screenshot sicuro della pagina web finale. |
| **Analisi Allegati & Sandbox** | **Any.Run**, **Joe Sandbox**, **Hybrid Analysis**, **oletools** (`oledump`) | Eseguire file sospetti o URL in una macchina virtuale isolata per osservare processi creati, connessioni C2 e modifiche al registro. |
| **Email Security Gateway** | **Microsoft Defender for Office 365**, **Proofpoint**, **Mimecast**, **FortiMail** | Caccia alle email su tutte le caselle aziendali (*Threat Explorer / Content Search*), quarantena e blocco mittenti. |

---

## 2. Procedura Standard di Contenimento & Remediazione (Runbook SOC)

Quando l'analisi conferma che l'email è un attacco di Phishing o Malware, il team SOC esegue questi **5 passaggi in ordine preciso**:

### Passo 1: Threat Hunting Interno (Quanti dipendenti l'hanno ricevuta?)
* Cerchi nei log dell'Email Gateway o del SIEM (es. *Microsoft Defender Threat Explorer*) usando come chiavi di ricerca: **indirizzo mittente**, **IP sorgente**, **Oggetto (`Subject`)**, **`Message-ID`** o **hash dell'allegato**.
* Ricavi l'elenco esatto di tutte le caselle aziendali che hanno ricevuto il messaggio (distinguendo tra *Recapitato in Posta in Arrivo* e *Bloccato in Quarantena*).

### Passo 2: Email Purge (Bonifica delle Caselle Postali)
* Esegui la rimozione centralizzata (**Hard Delete / Soft Delete**) dell'email malevola da tutte le caselle dei dipendenti che l'hanno ricevuta, prima che altri utenti la aprano.

### Passo 3: Blocco degli IOC sul Perimetro Aziendale
* **Email Gateway:** blocca l'indirizzo email del mittente, il dominio malevolo e l'IP del server sorgente.
* **Proxy Web / Firewall / DNS:** blocca i domini e gli URL di phishing/C2 estratti dall'email.
* **EDR (Defender / CrowdStrike / SentinelOne):** aggiungi gli hash **SHA-256** degli allegati malevoli nella lista di blocco globale (*Custom Indicators*).

### Passo 4: Verifica Interazione Utente e Protezione Identità
* Controlli sui log del **Proxy**, del **Firewall** e di **Entra ID / Active Directory** se qualche dipendente ha cliccato sul link o aperto l'allegato.
* **Se un utente ha cliccato o inserito credenziali:**
  1. **Reset immediato della password** dell'utente.
  2. **Revoca di tutte le sessioni attive e dei token MFA** (fondamentale contro gli attacchi *AiTM - Adversary-in-the-Middle* che rubano i cookie di sessione bypassando l'MFA!).
  3. Controllo di eventuali **regole di inoltro automatico** create dall'attaccante nella casella posta dell'utente.
  4. Scansione completa dell'endpoint con l'EDR (e isolamento dell'host se ha eseguito un allegato malevolo).

### Passo 5: Documentazione nel Ticket & Feedback all'Utente
* Compili il report finale con tutti gli IOC (*defanged*), la timeline dell'evento, il numero di caselle bonificate e le azioni eseguite.
* Invii una risposta di ringraziamento al dipendente che ha segnalato l'email (rinforzare la cultura della segnalazione è la miglior difesa per l'azienda).

---

[⬅️ Torna alla Scheda 02: Analisi Contenuto, Link e Allegati](02-analisi-contenuto-url-allegati.md) | [🏠 Torna all'Indice Principale (README.md)](README.md)
