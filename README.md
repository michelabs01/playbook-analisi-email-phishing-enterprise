# 📧 Playbook Enterprise: Analisi Forense delle Email Sospette & Phishing

> **Scopo del Playbook:** documentare l'intero processo operativo praticato dai professionisti in ambito **Enterprise e SOC (Security Operations Center)** quando viene segnalata un'email sospetta: dall'acquisizione del file sorgente fino all'analisi degli header SMTP, valutazione del Social Engineering, ispezione sicura di link e allegati, e contenimento su tutta l'infrastruttura aziendale.

![Workflow Enterprise Analisi Email Sospetta](assets/email-triage-workflow.gif)

---

## 1. Quando e Perché si Analizza un'Email in Azienda?

Oltre il **90% degli attacchi informatici aziendali** (furto di credenziali, *Business Email Compromise / CEO Fraud*, intrusione iniziale per Ransomware) parte da un'email. Un analista SOC interviene principalmente in tre scenari:
1. **Segnalazione Utente (*Phish Alert Button*):** un dipendente clicca sul pulsante "Segnala Phishing" in Outlook/Gmail.
2. **Alert dall'Email Security Gateway / SIEM:** sistemi come Proofpoint, Mimecast o Microsoft Defender bloccano o segnalano un'ondata di messaggi anomali.
3. **Threat Hunting Proattivo:** ricerca di campagne phishing già segnalate dal **CSIRT Italia (ACN)** o da feed di Threat Intelligence.

---

## 2. La Regola d'Oro Prima di Iniziare: Mai Fidarsi dello Screenshot

Per svolgere un'analisi forense professionale **serve sempre il file sorgente originale dell'email (`.eml` o `.msg`)**, mai uno screenshot né un semplice inoltro (*Forward*).
* **Perché?** Quando un utente inoltra normalmente un'email, il client di posta riscrive le intestazioni sostituendo l'IP e il server dell'attaccante con quelli dell'utente interno. Solo il file `.eml` originale conserva l'intera catena di trasporto SMTP (`Received:`), le firme crittografiche e il codice HTML grezzo.

![Mappa Completa Analisi Forense Email](assets/email-forensics-mappa.png)
*🔍 Suggerimento: clicca sull'infografica qui sopra per aprirla a schermo intero ad alta risoluzione (4500x3000 px) e fare zoom.*

---

## 3. I 4 Pilastri della Valutazione Enterprise

| Pilastro | Domanda Chiave dell'Analista | Elementi Verificati |
| :--- | :--- | :--- |
| **1. Origine & Autenticazione** | *Da quale server è partita davvero questa email?* | Catena `Received:` (dal basso verso l'alto), IP sorgente, `Return-Path`, `Reply-To`, **SPF, DKIM e DMARC**. |
| **2. Forma & Social Engineering** | *Come è scritta e quale leva psicologica usa?* | Urgenza artificiale, tono autoritario, richieste fuori procedura (bonifici/password), domini sosia (*Typosquatting* / *Punycode*). |
| **3. Link & Redirect** | *Dove porta davvero il pulsante o il QR Code?* | Discrepanza tra testo visibile e `href`, URL shortener, redirect multipli, analisi su **URLscan.io** (*defanged*). |
| **4. Allegati Sospetti** | *Cosa fa questo file se viene aperto su un PC?* | Estensioni doppie o pericolose (`.html`, `.iso`, `.one`, `.docm`), hash **SHA-256**, analisi statica e dinamica in **Sandbox**. |

---

## 🗺️ Indice delle Schede Operative

1. **[Scheda 01: Anatomia degli Header SMTP & Autenticazione (SPF, DKIM, DMARC e Comandi CLI)](01-analisi-header-autenticazione.md)**
2. **[Scheda 02: Analisi della Forma (Social Engineering), Link e Allegati (Statica & Sandbox)](02-analisi-contenuto-url-allegati.md)**
3. **[Scheda 03: Tools Enterprise e Procedura di Contenimento SOC (Hunting, Purge & Identity Reset)](03-tools-enterprise-risposta-soc.md)**
