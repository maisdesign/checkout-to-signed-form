# Cosa racconterei a un colloquio

Le cose di questo progetto che spiegherei a voce, in ordine di importanza. Gli ordini di
grandezza sono quelli del [README](README.it.md#risultati).

## In una frase

Ho trasformato un giro di carta ed email in un flusso automatico (cassa → documento PDF
compilato → firma → archivio) e l'ho costruito coordinando più agenti AI con regole che rendono
ogni "fatto" verificabile.

## Le sfide

- **Modelli PDF di terzi difettosi.** Campi omonimi su pagine diverse che si spuntavano a
  vicenda, riquadri fantasma, campi fuori dall'AcroForm, modelli senza campi. Invece di
  aggirarli caso per caso, li ho dichiarati rotti e riparati una volta, con script che cambiano
  la struttura senza toccare un pixel, verificati con il rendering delle pagine prima e dopo.
  Un modello ancora rotto ferma la compilazione con un errore chiaro.
- **Webhook che arrivano più volte.** WooCommerce riconsegna lo stesso ordine; senza un
  registro per riga scritto sotto lock sarebbero partiti PDF ed email doppi.
- **Capire quando un PDF è firmato** senza un'API del servizio di firma: due fonti (email
  autenticate con DKIM e DMARC, e il contenuto del file con `/ByteRange`), con regole precise
  su quale originale vale. È un'euristica, e lo dico: non verifica crittograficamente la firma.
- **Cambiare un sito in produzione senza paura.** Decine di funzioni dietro interruttori, tutte
  spente di default; dopo il primo avvio si accendono una o poche alla volta: il rollback di una funzione è un clic,
  quello di tutto è disattivare il plugin.
- **Coordinare più agenti** in parallelo senza che si pestino i piedi: worktree isolati, una
  bacheca condivisa, un gate di test unico, un revisore di un altro fornitore in sola lettura.

## Errori corretti

- **Una dipendenza non versionata.** Mancando in un worktree pulito, uno script era stato
  rilasciato senza la libreria PDF. Ora c'è un passo obbligatorio prima del rilascio e la CI
  installa le dipendenze bloccate.
- **Un recupero automatico troppo ambizioso** per i firmati: più giri di revisione hanno
  trovato difetti. L'ho sostituito con un caso peggiore semplice (file fermo, segnalato,
  sistemato a mano) e scritto la decisione in un ADR.
- **Allineamenti non rivisti.** Alcuni rami venivano riallineati al ramo principale dopo l'ok
  del revisore, quindi il merge finale conteneva modifiche non riviste. Regola nuova: si allinea
  prima della revisione, e un riallineamento successivo ha una revisione sua.
- **Un ripristino che ha annullato una correzione.** Dopo una prova a mutazione, il ripristino
  con git ha cancellato anche una correzione non ancora salvata. Ora si ripristina da una copia
  di backup del file, non dal controllo di versione.
- **Una prova che fissava la versione esatta**, e quindi si rompeva alla versione successiva:
  ora controlla "almeno questa versione".
- **Troppe accensioni insieme.** Accendere molte funzioni nella stessa finestra rendeva
  difficile capire quale avesse causato un errore: ora si accendono una o poche alla volta,
  con il comando di spegnimento già pronto.

## I numeri

Oltre 150 versioni del plugin in circa sei settimane, una settantina di moduli, oltre 100 file
di prova, una decina di ADR, oltre 600 commit, centinaia di issue tracciate. Misurano
l'attività, non i benefici: numeri di business non ce ne sono, perché non sono stati misurati
in modo pubblicabile.

## Cosa rifarei diversamente

- La mappa campo d'ordine → campo PDF dichiarativa fin dal primo giorno, non codice per
  ciascun modello.
- Tutte le prove nel gate di CI da subito: alcune prove in Node sono rimaste a lungo fuori.
- Le dipendenze controllate dalla CI dall'inizio.

## Limiti del metodo

Il coordinamento costa attenzione alla persona che decide: i "sì" diventano il collo di
bottiglia, ed è voluto. La quota d'uso dei revisori è un vincolo reale: le revisioni si mettono
in coda e i merge aspettano.
