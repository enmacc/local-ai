# local-ai

Assistente AI personale su testi e documenti, interamente locale. Un comando
da terminale, `ai`, che prende un'istruzione e un file e stampa la risposta.

Nessun account, nessuna chiave API, nessun costo, nessun dato che esce dalla
macchina. Il modello gira in Ollama, che ascolta solo su `127.0.0.1:11434`:
è un servizio raggiungibile unicamente da questo utente su questo computer.

## L'idea

Il modello fa solo la parte linguistica. L'estrazione del testo la fanno
strumenti normali e collaudati:

```text
documento  →  pdftotext / pandoc / tesseract  →  testo  →  modello  →  risposta
```

Questa divisione è il motivo per cui funziona su un portatile senza GPU: il
modello non deve capire il formato PDF, riceve già testo pulito.

## Requisiti

Tutto già presente su questa macchina.

| Strumento | A cosa serve | Obbligatorio |
| --- | --- | --- |
| `ollama` | esegue il modello in locale | sì |
| `curl`, `jq` | dialogo con il servizio locale | sì |
| `pdftotext`, `pdfinfo` | PDF con testo (`poppler-utils`) | per i PDF |
| `pdftoppm` + `tesseract` | OCR dei PDF scansionati (`ita`, `eng`) | per le scansioni |
| `pandoc` | `.odt`, `.docx`, `.rtf`, `.html`, `.epub` | per i documenti |

Modello in uso: `qwen3.5:4b` (3.3 GB). Scelto perché è il più grande che
resta reattivo su questa CPU — vedi [Prestazioni](#prestazioni).

## Installazione

Lo script si usa dov'è, oppure si collega al `PATH` per averlo da ogni
cartella:

```bash
ln -sf ~/Private/projects/local-ai/bin/ai ~/.local/bin/ai
```

Il symlink è risolto dallo script stesso, che ritrova così la cartella
`prompts/` anche se invocato da altrove.

## Uso

```bash
ai "riassumi in 5 punti" verbale.pdf        # istruzione libera + file
ai "come si scrive un .desktop file?"       # domanda secca
cat note.txt | ai "riordina per priorità"   # da pipe
```

Con un'istruzione salvata (`prompts/`, vedi sotto):

```bash
ai -p summary contratto.pdf
ai -p proofread lettera.md -o lettera-corretta.md
ai -p extract-data bolletta.pdf
```

### Opzioni

| Opzione | Effetto |
| --- | --- |
| `-p NOME` | usa l'istruzione in `prompts/NOME.md` |
| `-m MODELLO` | usa un altro modello Ollama (anche `$AI_MODEL`) |
| `-r DA-A` | solo queste pagine del PDF, es. `-r 3-7` |
| `-c N` | taglia l'input a N caratteri (anche `$AI_MAX_CHARS`) |
| `-o FILE` | salva la risposta su file, oltre a mostrarla |
| `-t` | attiva il ragionamento del modello: meglio, molto più lento |
| `-n` | stima dimensioni e tempi senza chiamare il modello |
| `-y` | non chiedere conferma sugli input lunghi |
| `-l` | elenca istruzioni salvate e modelli installati |
| `-h` | aiuto |

Le opzioni funzionano sia prima sia dopo il nome del file.

Prima di dare in pasto un documento grosso conviene sempre `-n`:

```bash
$ ai -n -p summary relazione.pdf
modello:     qwen3.5:4b
ragionamento: disattivato
input:       48210 caratteri, ~12052 token
lettura:     ~365s (stima a 33 token/s)
```

Sei minuti solo per leggerlo: meglio `-r` su un intervallo di pagine.

### Esempi eseguibili

In [`examples/`](examples/) ci sono tre casi pronti all'uso — un verbale da
riassumere, una fattura PDF da cui estrarre dati, un testo da correggere —
con l'output realmente prodotto dal modello e i difetti che ha mostrato.
Sono il modo più rapido per capire cosa aspettarsi.

## Istruzioni salvate

Un'istruzione riutilizzabile è un semplice file Markdown in `prompts/`. Il
nome del file, senza estensione, è il nome da passare a `-p`.

| Nome | Cosa fa |
| --- | --- |
| `summary` | riassunto in massimo 5 punti, senza inventare |
| `extract-data` | estrae date, importi, soggetti e scadenze in JSON |
| `proofread` | corregge ortografia e grammatica conservando tono e formato |

Aggiungerne una è il modo più economico di estendere lo strumento: nessuna
modifica al codice.

```bash
cat > prompts/translate-en.md <<'FINE'
Traduci in inglese il testo che segue.
Mantieni la formattazione e non tradurre i nomi propri né il codice.
Restituisci solo la traduzione.
FINE

ai -p translate-en lettera.md
```

Le istruzioni che funzionano meglio con un modello piccolo sono esplicite
sul formato della risposta e gli vietano di inventare. Le tre di partenza
sono scritte così, usale come modello.

## Prestazioni

Misurate su questo portatile (Ryzen 5 7530U, 12 thread, nessuna GPU
utilizzabile: la Radeon integrata non è supportata da Ollama, quindi gira
tutto su CPU) con `qwen3.5:4b`:

| Fase | Velocità |
| --- | --- |
| lettura dell'input | ~33 token/s |
| scrittura della risposta | ~10 token/s |

Tradotto in attese reali, dove il collo di bottiglia è **la lettura**, non
la risposta:

| Input | Attesa solo per leggerlo |
| --- | --- |
| una pagina A4 (~600 token) | ~20 s |
| 5 pagine | ~90 s |
| 2.617 token (misura reale) | 80 s |
| 40 pagine | ~15 min, e rischia di sfondare la finestra di contesto |

Da qui le due scelte di progetto:

- **Il ragionamento è disattivato per default.** `qwen3.5:4b` è un thinking
  model: lasciato libero produce centinaia di token di ragionamento a 10
  token/s, e una richiesta banale non rientra in cinque minuti. Lo script
  passa `--think=false`, e solo se il modello dichiara la capacità
  `thinking`. Con `-t` si riattiva, nascondendo il ragionamento.
- **Non c'è nessun agente.** Un agente rilegge il contesto a ogni passo e ne
  fa cinque o dieci: su questa macchina sono decine di minuti per operazione.
  Qui ogni invocazione è una domanda sola, con una risposta sola.

Un modello più grande (8B) andrebbe a circa metà di queste velocità. Su
questo hardware non conviene.

## Limiti da conoscere

- **È un modello da 4 miliardi di parametri.** Riassume, riscrive, traduce,
  estrae dati da un testo che ha davanti. Non ragiona su problemi complessi
  e quando non sa inventa in modo credibile. Va usato per sgrossare, e la
  risposta va riletta.
- **Non ha memoria.** Ogni invocazione è indipendente: non ricorda le
  precedenti. Per un seguito, rimetti nel comando il contesto che serve.
- **Non ha accesso a internet** e non conosce fatti recenti.
- **Non modifica niente di sua iniziativa.** Scrive su file solo con `-o`,
  e solo dove gli dici.
- **L'OCR è lento e imperfetto.** Su una scansione, conta minuti per pagina
  e aspettati errori sui numeri: verificali sempre sull'originale.

## Come estenderlo

Lo script è un singolo bash commentato, `bin/ai`, pensato per essere
modificato. I punti di innesto:

**Un nuovo tipo di istruzione** → un file in `prompts/`. Nessun codice.

**Un nuovo formato di file** → funzione `leggi_contenuto()`, aggiungi un ramo
al `case`. Esempio, i CSV che vuoi riassumere per colonne, o i `.eml`:

```bash
*.eml) python3 -c 'import email,sys; ...' "$file" ;;
```

**Un altro modello** → `-m`, o `AI_MODEL` nel tuo `.bashrc`. Lo script
rileva da solo se il nuovo modello supporta il ragionamento.

**Immagini.** `qwen3.5:4b` dichiara anche la capacità `vision`: potrebbe
descrivere foto e screenshot. Serve passare l'immagine in base64 nel campo
`images` di `/api/generate`, quindi sostituire la chiamata a `ollama run`
con `curl` verso l'API. È l'estensione più interessante rimasta.

**Risposte JSON garantite.** `ollama run --format json` costringe il modello
a produrre JSON valido: si sposa con `prompts/extract-data.md`, che oggi si
affida solo alle istruzioni.

**Cache delle estrazioni.** Rifare l'OCR dello stesso PDF due volte è tempo
buttato: una cartella `cache/` indicizzata sull'hash del file eviterebbe il
lavoro ripetuto.

Verifica dopo ogni modifica:

```bash
bash -n bin/ai                       # sintassi
./bin/ai -l                          # istruzioni e modelli
./bin/ai -n -p summary un-file.pdf   # estrazione e stima, senza modello
shellcheck bin/ai                    # se installato
```

## Perché non un servizio online gratuito

Era l'alternativa considerata, e per questo uso è esclusa. I termini del
piano gratuito di Google per l'API Gemini prevedono che i contenuti inviati
possano essere usati per migliorare i prodotti e letti da revisori umani; il
piano a pagamento è la via indicata per escluderlo. Esiste una sfumatura per
gli utenti SEE, Svizzera e Regno Unito, che secondo più fonti ricevono le
condizioni sui dati del piano a pagamento: da verificare nei termini
correnti, non da dare per buona.

Per file personali la questione non si pone affatto se il modello gira in
locale. I 3.3 GB su disco sono il prezzo della riservatezza.

Riferimento: [Gemini API billing](https://ai.google.dev/gemini-api/docs/billing).
Contenuto riformulato per conformità alle licenze delle fonti.

## Manutenzione

Il linter Markdown usa il `.markdownlint.json` nella root di `Private/`:

```bash
cd ~/Private && npx markdownlint-cli@0.33.0 "projects/local-ai/*.md" "projects/local-ai/examples/*.md"
```

I file in `prompts/` sono esclusi di proposito: non sono documenti ma testo
che finisce dentro al prompt, e il titolo H1 richiesto da `MD041`
inquinerebbe l'istruzione data al modello.

Aggiornare il modello, quando serve:

```bash
ollama pull qwen3.5:4b
ollama list                  # cosa occupa spazio
ollama rm NOME               # liberare spazio
```
