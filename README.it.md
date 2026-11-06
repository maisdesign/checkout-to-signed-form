# Dal carrello al documento firmato

*Automatizzare la raccolta di documenti firmati dopo un acquisto WooCommerce: un caso di studio
di Marco Cardia.*

[English version](README.md)

> Caso di studio anonimizzato: organizzazione, siti, prodotti e servizi dell'organizzazione e
> persone sono sostituiti da descrizioni generiche; i nomi delle tecnologie pubbliche usate
> restano. Non contiene codice di produzione né dati di clienti.

## Il problema

Un'organizzazione vende servizi online tramite un sito WooCommerce (qui "il negozio"). Per
molti servizi l'acquisto non basta: il cliente deve anche compilare e firmare un **documento
richiesto per completare il servizio**. Prima del progetto:

- i dati anagrafici si raccoglievano a parte, spesso su carta o via email;
- l'ufficio ricopiava a mano i dati dell'ordine nei moduli PDF;
- la firma e la raccolta dei moduli firmati erano un giro di email;
- le personalizzazioni del sito vivevano come snippet di codice salvati nel database, senza
  storia delle versioni, senza diff e senza prove.

Obiettivo: il cliente compra, inserisce i dati una volta sola in cassa, e il modulo giusto
arriva all'ufficio **già compilato**, pronto per la richiesta di firma elettronica; i moduli
firmati si archiviano da soli.

## Architettura

```
 Cassa WooCommerce                Google Apps Script                    Google Drive
 ┌──────────────────┐  webhook   ┌──────────────────────────┐   PDF    ┌────────────────┐
 │ plugin modulare  │──────────▶ │ doPost: verifica token,  │────────▶ │ "Da firmare"   │
 │ (campi cliente,  │  ordine    │ sceglie il modulo per    │          └───────┬────────┘
 │  voce del modulo │  JSON      │ ogni riga, compila il    │  email           │ firma elettronica
 │  sulla riga)     │            │ PDF AcroForm, avvisa     │──▶ ufficio       │ (richiesta a mano)
 └──────────────────┘            │ l'ufficio                │                  ▼
                                 └──────────────────────────┘          ┌────────────────┐
                                 elaborazione periodica:               │ "Firmati"      │
                                 riconosce i firmati e li sposta ────▶ │ + originali    │
                                                                       └────────────────┘
```

### 1. Il plugin WordPress a moduli accendibili

Tutte le funzioni su misura del sito stanno in **un solo plugin** versionato in git. Dentro, un
**registro dei moduli**: ogni funzione (campi della cassa, regole di pagamento, correzioni di
accessibilità, dati strutturati SEO, ritentativo dei webhook...) è un file a sé con una voce
nel registro che ne dichiara area, nome, descrizione, cosa succede se lo si spegne e se
richiede WooCommerce. Una pagina di amministrazione mostra un interruttore per modulo.

Regole del registro (pseudo-codice illustrativo, non il codice originale):

```text
accesi = leggi_opzione("moduli") ; se non è una mappa -> tutto spento   # stato sicuro
per ogni modulo nel registro:
    se acceso e (non richiede WooCommerce o WooCommerce è attivo):
        carica il file del modulo
# un modulo NUOVO arriva sempre spento;
# un modulo nato dalla divisione di uno acceso eredita "acceso" finché non lo si salva
```

Conseguenze pratiche: il deploy è "copia la cartella", il rollback è "spegni l'interruttore" (o
"disattiva il plugin": spegne tutto in un gesto), e la differenza fra ambiente di prova e
produzione è un `git diff`.

### 2. Il webhook

WooCommerce invia l'ordine a una web app Apps Script a ogni aggiornamento. Lo script:

- rifiuta le chiamate senza il token condiviso (il token sta nelle proprietà dello script,
  mai nel codice);
- lavora solo negli stati d'ordine utili (pagato o in attesa di bonifico);
- è **idempotente**: un registro per ordine e per riga, scritto sotto lock, impedisce secondi
  PDF e seconde email quando WooCommerce riconsegna lo stesso ordine;
- tiene dell'ordine solo i campi che servono al modulo e all'email.

Lato sito, un modulo del plugin ritenta le consegne fallite e un'azione nell'ordine permette
all'ufficio di chiedere la rigenerazione del modulo.

### 3. Compilazione dei PDF AcroForm

Ogni servizio è abbinato a un modello PDF e a una "voce" (quale casella spuntare).
L'abbinamento si fa senza toccare codice: da una tendina nella scheda prodotto, oppure da un
foglio di calcolo che vince come override. Lo script apre il modello da Drive e lo compila con
**pdf-lib**, per **nome dei campi** dell'AcroForm (su un modello restano poche posizioni scritte
a coordinate). Più righe dello stesso ordine che finiscono
sullo stesso modulo vengono **unite in un PDF solo** con più caselle spuntate, con chiavi di
registro deterministiche per non creare doppioni nei reinvii.

Molti modelli PDF forniti da terzi erano **difettosi** (campi omonimi su pagine diverse che si spuntavano
a vicenda, riquadri sovrapposti, riquadri "fantasma" appesi a pagine non più presenti, campi
non registrati nell'AcroForm, modelli senza alcun campo). Per questi ci sono script di
riparazione una tantum che correggono la struttura senza cambiare un pixel delle pagine. Un
modello a cui mancano i campi che il codice si aspetta **ferma** la compilazione con un errore chiaro, invece di
produrre un PDF sbagliato.

### 4. Firma elettronica e archiviazione

La richiesta di firma resta un gesto dell'ufficio (Google eSignature). I campi firma si mettono
**una volta** sul modello: ogni PDF compilato da quel modello li eredita già in posizione.

Un'elaborazione periodica sposta i firmati da "Da firmare" a "Firmati" riconoscendoli per due vie:

1. **email di conferma** del servizio di firma, letta in sola lettura e accettata solo se
   autentica (mittente unico e tutte le intestazioni `Authentication-Results` del server di
   posta con DKIM e DMARC superati, confrontate per intero);
2. **contenuto del file**: la copia firmata contiene più occorrenze di `/ByteRange` (firma
   `adbe.pkcs7` aggiunta in coda) dell'originale; prima si confrontano le dimensioni per non
   leggere le copie ancora in attesa, e l'originale vale solo se è registrato come creato
   dallo script e nato prima della copia. È un'euristica: questo controllo non verifica
   crittograficamente la firma né l'identità del firmatario.

## Decisioni e trade-off

| Decisione | Alternativa scartata | Prezzo accettato |
|---|---|---|
| Snippet del database → un plugin con interruttori | Lasciare gli snippet | Nomi interni storici non rinominati per non perdere lo stato degli interruttori |
| Campi della cassa definiti in codice, generati da un export della configurazione | Configurarli dall'interfaccia di un plugin di terze parti | Cambiare un'etichetta dall'interfaccia non ha più effetto (la pagina lo dice) |
| Validazione lato server delle opzioni disponibili in cassa | Affidarsi a una funzione a pagamento di un plugin di terzi | Una regola in più da mantenere agli aggiornamenti di quel plugin |
| Moduli nuovi accesi in produzione uno o pochi alla volta, con il comando di spegnimento pronto | Accendere tutto insieme | Più passaggi, ma un problema si ricollega subito al modulo che l'ha causato |
| Firmati riconosciuti dal contenuto **senza** recupero automatico dei giri interrotti | Recupero automatico | Il caso peggiore è un file fermo, segnalato nel log e sistemato a mano: dopo la revisione si è scelta la soluzione più semplice |
| Richiesta di firma manuale | Automatizzarla | Un passaggio umano in più, ma nessuna automazione non verificata verso il cliente |
| Abbinamento servizio → modulo da foglio/scheda prodotto | Mappa nel codice | Validazione delle righe del foglio: una riga sbagliata produce un avviso "nessun modulo automatico" invece di un PDF sbagliato |

Le decisioni sono registrate come ADR brevi (contesto, opzioni, decisione, conseguenze, come
tornare indietro).

## Risultati

Ordini di grandezza, arrotondati apposta:

- **oltre 150 versioni** del plugin in circa sei settimane, ciascuna con una riga di changelog;
- **una settantina di moduli** attivabili singolarmente, in otto aree (cassa, accessibilità,
  interfaccia, pagamenti, SEO, catalogo, ordini e documenti, manutenzione);
- **oltre 100 file di prova** per il plugin e una quindicina per lo script; il gate in CI esegue
  tutti i banchi PHP e la maggior parte delle prove in Node;
- **una decina di decisioni** architetturali scritte come ADR;
- **oltre 600 commit**, più di 200 arrivati nel ramo principale tramite pull request;
  **centinaia di issue** tracciate;
- procedure di **rollback documentate** per gli interventi sui siti, con copie dei dati e
  istruzioni di ripristino.

Non ci sono, volutamente, numeri di business (ordini, fatturato, tempi dell'ufficio): non sono
stati misurati in modo pubblicabile.

## Come è stato costruito

Una persona che coordina più agenti AI da riga di comando: Claude Code come orchestratore,
Gemini (tramite la CLI agy) che scrive la maggior parte del codice in worktree git isolati, OpenAI Codex come
revisore in sola lettura, beads per le issue. Il metodo è raccolto in
[Gatecraft](https://github.com/maisdesign/gatecraft), una skill per Claude Code:
orchestrazione multi-agente in cui "fatto" non è mai una prova. Dettagli in [METODO.md](METODO.md).

## Cosa contiene questo repository

- [README.md](README.md): questa pagina in inglese.
- [METODO.md](METODO.md): il modo di lavorare con più agenti AI e le regole di sicurezza.
- [RIUSABILE.md](RIUSABILE.md): le parti che potrebbero diventare moduli generici, con le stime di sforzo.
- [COLLOQUIO.md](COLLOQUIO.md): cosa racconterei a un colloquio: sfide, errori corretti, lezioni.
- [CONTROLLO-SEGRETI.md](CONTROLLO-SEGRETI.md): la checklist da eseguire prima di ogni pubblicazione.

Il codice per ora non è incluso: le parti riusabili verranno riscritte da zero con dati finti.

## Licenza

Testi: [CC BY 4.0](LICENSE). Il codice che verrà aggiunto: MIT.
