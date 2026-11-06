# Parti riutilizzabili

Nessun codice copiato: per ogni parte, cosa fa, cosa andrebbe generalizzato per un'altra
azienda e uno sforzo stimato (S = giorni, M = una o due settimane, L = di più). Le stime sono
**dedotte** dalla lettura del codice, non misurate. Qualsiasi estrazione si fa con **dati
finti**, riscrivendo il codice da zero, e dopo la checklist di
[CONTROLLO-SEGRETI.md](CONTROLLO-SEGRETI.md).

Ordine previsto: prima il registro dei moduli (5), poi il controllo di autenticità delle email
(4), poi la diagnosi dei modelli PDF (2).

## 1. Compilazione di PDF AcroForm da ordini WooCommerce

**Cosa fa.** Riceve l'ordine via webhook, sceglie per ogni riga il modello PDF e la voce,
compila il modello quasi solo per nome dei campi (e si ferma con un errore chiaro se il modello non ha i
campi attesi), unisce più righe sullo stesso modulo, salva il PDF e avvisa l'ufficio. Idempotente rispetto alle riconsegne.

**Da generalizzare.**
- La mappa "campo d'ordine → campo PDF" oggi è un dizionario comune più codice per ciascun
  modello (composti, eccezioni, caselle): andrebbe resa del tutto dichiarativa (un file di configurazione per modello, con trasformazioni tipo data, importo,
  casella sì/no).
- Il catalogo dei modelli e delle voci è specifico: va sostituito da modelli di esempio
  inventati.
- Dipende da Apps Script e Drive; una versione generica potrebbe separare il "motore di
  compilazione" (pdf-lib, funzioni pure) dall'"adattatore" (Drive, file system, S3).

**Sforzo:** M (motore + configurazione dichiarativa + modello finto + banco di prova).

## 2. Riparazione dei modelli PDF

**Cosa fa.** Script una tantum che correggono modelli PDF difettosi senza toccare l'aspetto
delle pagine: unificano o separano campi con lo stesso nome su pagine diverse, rinominano
campi con caratteri invisibili, rimettono nell'AcroForm i campi non registrati, eliminano i
riquadri "fantasma" che puntano a pagine non presenti, tolgono riquadri sovrapposti.

**Da generalizzare.**
- Oggi ogni script ha una tabella di correzioni scritta per un modello preciso: servirebbe una
  CLI con un **report diagnostico** (campi omonimi, riquadri orfani, caratteri invisibili nei
  nomi, campi fuori AcroForm) e correzioni descritte in un file.
- Servono PDF di prova costruiti apposta con i difetti noti.

**Sforzo:** M. La diagnosi da sola è S ed è probabilmente la parte più utile ad altri.

## 3. Riconoscimento della firma dal contenuto del PDF

**Cosa fa.** Decide se una copia di un PDF è stata firmata confrontandola con l'originale:
prima le dimensioni (uguali = ancora in attesa, non si legge), poi il numero di occorrenze di
`/ByteRange` (una firma `adbe.pkcs7` aggiunge un aggiornamento incrementale in coda).
L'originale vale solo se è stato creato dal sistema e prima della copia.

**Da generalizzare.**
- È un'**euristica**, non una verifica crittografica: non controlla che la firma sia valida
  né chi l'abbia apposta. Una versione pubblica deve dirlo chiaramente e, se serve, offrire la
  verifica vera con una libreria di firma.
- Le regole sull'origine dell'originale dipendono dal registro dello script.

**Sforzo:** S per l'euristica con test; M con la verifica crittografica.

## 4. Flusso Drive + firma elettronica

**Cosa fa.** Cartelle "Da firmare" / "Firmati" / "Originali non firmati"; un trigger
periodico unisce due fonti (email di conferma autenticate e contenuto dei file), sposta i
firmati, gestisce omonimi (non sposta, segnala), giri interrotti (ricordo scritto prima di
spostare), finestra temporale e un recupero manuale su un periodo più lungo. Un riepilogo
giornaliero segnala ciò che resta da sistemare.

**Da generalizzare.**
- Il controllo di autenticità delle email (mittente unico, `Authentication-Results` con DKIM e
  DMARC superati, confronto esatto dei domini) è riusabile così com'è ed è la parte più
  interessante da mostrare.
- Nomi di cartelle, account e finestre temporali vanno in configurazione.
- Il comportamento dipende da come il servizio di firma nomina le copie: va isolato in un
  adattatore.

**Sforzo:** M.

## 5. Registro dei moduli accendibili (plugin WordPress)

**Cosa fa.** Un plugin unico con un registro di moduli; ogni modulo ha un interruttore,
un'area, una descrizione, cosa succede spegnendolo, la dipendenza da WooCommerce. Default tutto
spento; opzione corrotta = tutto spento; moduli divisi che ereditano lo stato del modulo
d'origine; sezione "superati"; changelog mostrato nella pagina stessa.

**Da generalizzare.**
- È già quasi generico: va tolto ogni modulo specifico e lasciato uno scheletro con due o tre
  moduli di esempio (un campo in cassa, un fix di accessibilità, un dato strutturato).
- Prefissi, testi dell'interfaccia e traduzioni.

**Sforzo:** S per lo scheletro; M con moduli di esempio, banchi di prova e i18n.

## 6. Altri candidati

- **Plugin di cassa**: campi del cliente generati da un export della configurazione invece
  che scritti a mano; validazione lato server delle opzioni disponibili in cassa.
  Riusabile come esempio, molto legato al caso specifico. Sforzo M.
- **Orchestrazione multi-agente**: è già pubblica come
  [Gatecraft](https://github.com/maisdesign/gatecraft), una skill per Claude Code.
