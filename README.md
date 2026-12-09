# Preventivatore Yuxme

Pagina statica per preparare preventivi e contratti Yuxme (PMI e studi
commercialisti). Non ha server: calcoli, PDF e controlli avvengono nel browser.

## Uso

```bash
python3 build.py          # rigenera index.html e artifact.html
node test/calc.test.js    # verifica le regole di prezzo
```

- `index.html` è la versione autonoma (GitHub Pages o qualsiasi server).
- `artifact.html` è la versione per claude.ai.

## Password (facoltativa)

Il sito è pubblicato senza password. Per proteggerlo, la build può cifrare la
pagina: `PREVENTIVATORE_PASSWORD='…' python3 build.py`. In quel caso i sorgenti
in chiaro vanno tolti dal repository pubblico, altrimenti la protezione è solo
apparente.

## Struttura

| Percorso | Contenuto |
|---|---|
| `src/page.html` | Markup delle viste |
| `src/style.css` | Stile, allineato a yuxme.it |
| `src/js/00-config.js` | **Listino**, etichette, marchio, impostazioni |
| `src/js/20-calc.js` | Regole di prezzo (funzioni pure, testate) |
| `src/js/30-validators.js` | Controlli su CF, P.IVA, date, IBAN |
| `src/js/40-quote.js` | Foglio del preventivo: anteprima e PDF |
| `src/js/50-contract-text.js` | Testi dei contratti |
| `src/js/51-contract.js`, `52-contract-pdf.js` | Campi compilabili e PDF del contratto |
| `src/js/60-pmi.js`, `61-studio.js` | Le due pagine di preventivo |
| `src/js/80-output.js` | Download, email, cancellazione dei dati |
| `src/js/05-abi.js`, `data/abicab.txt.gz` | Banche e sportelli per leggere l'IBAN (generati da `tools/abicab.py`) |
| `vendor/` | jsPDF 2.5.1, jsPDF-AutoTable 3.8.2, font della pagina; `pdf-fonts/` Carlito (SIL OFL) per i PDF dei contratti |
| `server/Code.gs` | Servizio di invio email (Google Apps Script) |
| `CONTRATTI-DIFFERENZE.md` | Differenze tra i contratti originali e quelli generati |

## Regole commerciali

- I prezzi di listino sono minimi: si possono alzare, mai abbassare.
- Gli sconti esistono solo per il Light Plus (sconto % e 1-3 mesi al 50% o gratuiti).
- Lo sconto di fascia Light vale sull'intero cumulo di licenze Light + Light Plus.
- Righe: quelle di libro giornale indicate dallo studio (senza moltiplicatore) oppure fatture × 6 (ordinarie) / × 3 (semplificate); corrispettivi e prospetto del personale (60 documenti) si aggiungono sempre × 6 / × 3.
- Full: inclusi 1.500 documenti (ordinaria), 500 (holding, semplificata); righe oltre soglia al prezzo della fascia Light.
- PMI (minimi): holding 2.500 €, semplificata 2.700 €, ordinaria fino a 500 documenti 2.900 €, da 501 a 1.500 documenti 3.300 €. Documenti = fatture attive + passive + corrispettivi (1 × 12) + prospetto del personale (5 × 12).
- Canone mensile = importo annuo / 12, mostrato con e senza IVA.
- Modulo Excel per gli studi: `assets/modulo-clienti.xlsx`, generato da `tools/modulo.py`; letto nel browser da `62-modulo.js`.
- Forfettario diretto (preventivo e contratto, pulsante "Forfettaria" nella scheda PMI): 200 € l'anno minimo, 100 documenti inclusi, poi 1,50 €/documento; PEC opzionale 40 € + IVA l'anno. Contratto: bozza derivata dal testo PMI (senza IVA, IRAP, 770, bilancio), da far validare.
- Forfettarie: 200 € fissi per cliente in ogni servizio; in Light contano per la fascia, come ogni altra licenza.

Per cambiare un prezzo si modifica `LISTINO` in `00-config.js` e si rilancia la build.

## Privacy

Requisito: i dati dei clienti non devono restare da nessuna parte.

- Nessun salvataggio: niente localStorage, cookie o database.
- Nessuna trasmissione: la versione autonoma ha una Content-Security-Policy che
  blocca le connessioni verso altri siti. L'unico file richiesto dopo il
  caricamento è l'elenco degli sportelli, dallo stesso sito e uguale per tutti.
- I dati si azzerano con "Cancella i dati", alla chiusura della scheda e dopo
  60 minuti di inattività.
- I dati escono solo per azione dell'utente: PDF salvato sul dispositivo ed
  email (sempre con `MAIL_CC` in copia).
- Se il servizio di invio è attivo, è l'unica destinazione di rete ammessa
  dalla Content-Security-Policy.

## Invio email

Senza configurazione ci sono tre pulsanti: Gmail in una nuova scheda, app di
posta del dispositivo (entrambi con destinatario e copia già scritti, PDF da
allegare a mano) e, dove il sistema lo consente, "Condividi il PDF" (PDF già
allegato, destinatario e copia da scrivere). Per l'invio diretto con allegato
e copia garantita:

1. Vai su https://script.google.com con l'account da cui devono partire le
   email e crea un progetto nuovo. Incolla il contenuto di `server/Code.gs`.
2. Nella funzione `impostaCodice` scrivi un codice di almeno 10 caratteri,
   premi **Esegui** e autorizza. Poi cancella il codice dal file e salva.
3. **Esegui il deployment → Nuovo deployment → App web**. Esegui come: *me*.
   Accesso: *chiunque*. Copia l'indirizzo che termina con `/exec`.
4. Incolla l'indirizzo in `MAIL_ENDPOINT` (`src/js/00-config.js`), rilancia
   `python3 build.py` e pubblica.
5. Comunica il codice di invio, a voce o per canale riservato, a chi deve usarlo.

Il servizio non salva i dati che riceve: conserva solo un contatore giornaliero.
L'email inviata resta nella cartella "Inviati" dell'account, come ogni email.
L'accesso "chiunque" è necessario perché la pagina non ha login: la protezione
è il codice di invio, più il tetto giornaliero e il testo fisso dell'email.
Per cambiare codice si ripete il punto 2.

## Punti aperti

- Testo dei contratti: da far rileggere a chi li gestisce, con `CONTRATTI-DIFFERENZE.md` alla mano.
- Semplificata e forfettaria in Full: bozza in revisione.
- Elenco banche e sportelli: fonte non ufficiale (abicab.nicogis.it, dati di
  gennaio 2024), con nomi in parte superati. Da sostituire con l'archivio ufficiale.
- Numero del preventivo: data e ora di creazione, non un progressivo comune.
- Holding come PMI diretta: 2.500 € l'anno (deciso il 18/11/2026); soglia di 1.500 documenti ripresa dal Full studi, da confermare.
- Validità proposta: 30 giorni (`VALIDITA_GIORNI`), da confermare.
