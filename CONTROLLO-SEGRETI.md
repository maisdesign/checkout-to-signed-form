# Controllo segreti prima di pubblicare

> Da eseguire **prima di ogni** push o aggiornamento del repository.
> Pubblicare è un'azione verso l'esterno: serve il sì esplicito del proprietario, ogni volta.
> Rollback di una pubblicazione sbagliata: rendere privato o cancellare il repository **e**
> considerare compromesso tutto ciò che è uscito (ruotare token, revocare deployment). La storia
> git pubblica va considerata copiata da terzi nel momento in cui è online.

## 1. Scansione automatica

```bash
# dalla radice del repository, sulla storia git e sui file non ancora committati
gitleaks detect --source . --redact --verbose          # storia
gitleaks detect --source . --no-git --redact --verbose # file correnti
```

- Esito atteso: zero risultati. Ogni risultato si guarda a mano; non si "silenzia" con
  un'allowlist senza scrivere perché.
- Se si copia codice da un repository privato: la scansione va fatta **anche sul
  repository di origine**, e il codice si copia come file nuovi (niente storia importata).

## 2. Ricerca per pattern

Da lanciare dalla radice. Ogni riga trovata va classificata: dato innocuo, da riscrivere, da
togliere.

```bash
grep -rnI '@' .                                   # email, handle
grep -rniE 'https?://|www\.' .                     # URL
grep -rniE '\b[a-z0-9-]+\.[a-z]{2,}\b' .                # domini nudi
grep -rnI 'AKfy' .                                 # ID di deployment Apps Script
grep -rniE 'docs\.google|drive\.google|script\.google' .
grep -rnE '\b1[A-Za-z0-9_-]{30,}\b' .              # ID lunghi di file/script Google
grep -rnE '\b[A-Za-z0-9_-]{32,}\b' .               # token e chiavi generiche
grep -rnE '\b[0-9]{4,}\b' .                        # numeri d'ordine, ID prodotto, anni
grep -rniE 'staging|produzione|production|ssh|server|host' .
grep -rniE 'password|token|secret|apikey|api_key|bearer' .
```

Gli identificativi fiscali e bancari si verificano con un elenco di pattern mantenuto fuori dal
repository.

Più una lista di **parole vietate** tenuta fuori dal repository (nome dell'organizzazione e dei
siti, iniziali usate nei prefissi, nomi delle organizzazioni partner, nomi dei prodotti e servizi
dell'organizzazione, nomi e cognomi di colleghi, account email) da cercare con `grep -rniFf <file-parole-vietate> .`.

## 3. Revisione a mano

- [ ] Nessun nome di cliente o collega; i ruoli al posto delle persone.
- [ ] Nessun numero d'ordine, ID prodotto, ID di file, cartella, script o deployment.
- [ ] Nessun URL o nome host di siti, ambienti di prova o server; nessun alias SSH.
- [ ] Nessun nome dell'organizzazione, dei siti, dei prodotti e servizi dell'organizzazione, dei
      partner (i nomi delle tecnologie pubbliche restano); nessun prefisso di codice che ne
      contenga le iniziali.
- [ ] Nessun dettaglio identificativo del contesto operativo (gli esempi specifici stanno nella
      lista privata).
- [ ] Nessun PDF, screenshot, logo, testo dei moduli ufficiali, evidenza di produzione.
- [ ] Nessun file interno nel commit pubblico (vedi `.gitignore`).
- [ ] Metadati: autore e committer contengono solo il nome e l'email noreply dell'autore del
      portfolio, nessun altro nome o email (`git log --format='%an %ae %cn %ce' | sort -u`).
- [ ] Immagini eventualmente aggiunte: niente EXIF, niente dati visibili negli angoli.
- [ ] Una seconda persona (o un revisore in sola lettura) rilegge il tutto con questa lista.
