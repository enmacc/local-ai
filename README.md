# local-ai

Assistente AI personale su testi e documenti, interamente locale. Due comandi
da terminale: `ai`, che prende un'istruzione e un file e stampa la risposta, e
`ai-translate`, che traduce un PDF producendo originale e traduzione
affiancati.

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
| `python3` | `ai-translate` | per tradurre |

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
| `-T N` | temperatura da 0 a 2: bassa = ripetibile, alta = creativa |
| `-r DA-A` | solo queste pagine del PDF, es. `-r 3-7` |
| `-c N` | taglia l'input a N caratteri (anche `$AI_MAX_CHARS`) |
| `-o FILE` | salva la risposta su file, oltre a mostrarla |
| `-t` | attiva il ragionamento del modello: meglio, molto più lento |
| `-n` | mostra dimensioni, tempi e contesto senza chiamare il modello |
| `-y` | procedi senza chiedere conferma |
| `-l` | elenca istruzioni salvate e modelli installati |
| `-h` | aiuto |

Le opzioni funzionano sia prima sia dopo il nome del file.

Variabili d'ambiente: `AI_MODEL`, `AI_CTX`, `AI_MAX_CHARS`, `AI_OCR_LANGS`,
`AI_TIMEOUT`, `OLLAMA_HOST`.

Prima di dare in pasto un documento grosso conviene sempre `-n`:

```bash
$ ai -n -p summary relazione.pdf
modello:      qwen3.5:4b
temperatura:  default del modello
ragionamento: disattivato
input:        48210 caratteri, ~12063 token (istruzione inclusa)
contesto:     4096 token, di cui 3496 utilizzabili per l'input
verdetto:     NON CI ENTRA, eccede di ~8567 token
lettura:      ~365s (stima a 33 token/s)
```

Due informazioni distinte: quanto ci metterebbe, e se ci entra. La seconda
conta di più, ed è spiegata subito sotto.

## La finestra di contesto

Il modello legge una quantità limitata di testo per volta, e nel conteggio
rientrano **sia la domanda sia la risposta**. Il valore non è quello che il
modello dichiara di saper gestire: è quello con cui Ollama lo esegue.

Verificabile a modello caricato:

```console
$ ollama ps
NAME          SIZE      PROCESSOR    CONTEXT
qwen3.5:4b    3.1 GB    100% CPU     4096
```

`qwen3.5:4b` dichiara 262.144 token di contesto, ma il default di Ollama è
**4096**. Lo script lo richiede in modo esplicito, così il limite è noto e
non va indovinato: 4096 token meno 600 tenuti da parte per la risposta, cioè
circa 14.000 caratteri di input — sette o otto pagine.

Il motivo per cui questo conta più della lentezza: **superando il limite, il
testo in eccesso viene scartato senza avviso**. Il modello risponde
tranquillamente su un documento di cui ha visto solo una parte, e la risposta
sembra perfettamente valida. Per questo lo script si ferma invece di
procedere:

```console
$ ai -p summary relazione-lunga.pdf
ai: l'input non entra nel contesto: ~7211 token contro 3496 disponibili.
ai: Proseguendo, le parti in eccesso vengono troncate senza preavviso.
ai: Rimedi: -r per limitare le pagine, -c per i caratteri, oppure AI_CTX=8192
    per allargare il contesto (più RAM e più tempo).
Procedo comunque, accettando il troncamento? [s/N]
```

Tre modi per uscirne, in ordine di preferenza:

1. **`-r DA-A`** — lavora sulle pagine che ti interessano. Quasi sempre la
   risposta giusta: su un contratto di 40 pagine, le clausole che cerchi
   stanno in tre.
2. **`-c N`** — taglia l'input a un numero di caratteri. Grossolano, ma utile
   quando il documento è ordinato e la parte buona sta all'inizio.
3. **`AI_CTX=8192`** — allarga la finestra. Funziona, ma ogni token in più
   costa memoria e tempo di lettura, e su questa CPU il tempo cresce in
   fretta. Lo script suggerisce il valore minimo che servirebbe.

Senza terminale (in uno script, in una pipe) lo script si interrompe con
errore anziché troncare in silenzio. Con `-y` procede comunque, accettando
il troncamento in modo esplicito.

### Esempi eseguibili

In [`examples/`](examples/) ci sono tre casi pronti all'uso — un verbale da
riassumere, una fattura PDF da cui estrarre dati, un testo da correggere —
con l'output realmente prodotto dal modello e i difetti che ha mostrato.
Sono il modo più rapido per capire cosa aspettarsi.

## Istruzioni salvate

Un'istruzione riutilizzabile è un semplice file Markdown in `prompts/`. Il
nome del file, senza estensione, è il nome da passare a `-p`.

| Nome | Cosa fa | Temperatura |
| --- | --- | --- |
| `summary` | riassunto in massimo 5 punti, senza inventare | default |
| `extract-data` | estrae date, importi, soggetti e scadenze in JSON | 0.1 |
| `proofread` | corregge ortografia e grammatica conservando tono e formato | 0.2 |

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

### Temperatura per istruzione

Un prompt può dichiarare la propria temperatura in un front matter iniziale,
che lo script interpreta e **non** invia al modello:

```markdown
---
temperature: 0.1
---
Estrai dal testo che segue i dati strutturati...
```

A cosa serve: la temperatura governa quanto il modello varia tra esecuzioni
diverse. Al valore predefinito (1, alto) lo stesso comando sullo stesso file
dà risposte diverse ogni volta. A 0.1 l'output diventa ripetibile — due
esecuzioni di `extract-data` sulla stessa fattura hanno prodotto un JSON
identico byte per byte.

La distinzione da tenere a mente: **la temperatura bassa rende ripetibili,
non corretti**. Gli errori di contenuto restano, semplicemente si ripetono
uguali. È comunque ciò che serve quando l'output va in pipe verso `jq` o un
altro comando, dove una struttura che cambia a ogni giro è inutilizzabile.

La regola che si ricava dagli esempi: bassa per estrarre e correggere, lasciata
al modello per riassumere e riformulare. Si sovrascrive al volo con `-T`.

## Tradurre un PDF affiancato

`bin/ai-translate` è il secondo strumento del progetto: prende un PDF in una
lingua e produce una pagina HTML con l'originale e la traduzione in due
colonne, tradotta a blocchi dal modello locale.

```bash
ai-translate racconto.pdf                      # tutto, in italiano
ai-translate racconto.pdf -f 1 -l 12           # solo le pagine 1-12
ai-translate racconto.pdf --glossario nomi.txt # nomi e termini fissi
ai-translate racconto.pdf -n                   # piano e stima, senza tradurre
ai-translate racconto.pdf --mostra-prompt      # cosa riceve il modello
```

È in Python e non in bash come `ai` perché il lavoro qui è ricostruire i
paragrafi, riunire le parole spezzate a fine riga e contare i token per
riempire i blocchi: manipolazione di testo, dove bash diventa illeggibile.

### Dove sta il prompt

In `prompts/templates/translate.md`, un file di testo che puoi aprire e
modificare senza toccare il codice, con lo stesso front matter dei prompt di
`ai`:

```markdown
---
temperature: 0.2
---
Traduci in {lingua_arrivo} il testo {lingua_partenza} che segue.

Regole:

- Traduci tutto il testo, senza riassumere, commentare o aggiungere nulla.
...
{glossario}
--- TESTO ---
{testo}
```

I quattro segnaposto vengono riempiti a ogni blocco: `{lingua_partenza}`,
`{lingua_arrivo}`, `{glossario}` e `{testo}`. Nessuno è obbligatorio — se
togli `{testo}`, il brano viene accodato in fondo.

Sta in una sottocartella di `prompts/` perché `ai -l` elenca solo
`prompts/*.md`: un modello pieno di segnaposto non ha senso passarlo a
`ai -p`.

Per vedere esattamente cosa riceve il modello, segnaposto risolti compresi:

```bash
ai-translate --mostra-prompt racconto.pdf
```

È il modo giusto per mettere a punto le regole: modifichi il file, guardi il
prompt, provi su due pagine con `-f 1 -l 2`. Con `--istruzione FILE` ne usi
uno alternativo senza toccare quello buono, utile per confrontare due
formulazioni sullo stesso brano.

La temperatura dichiarata nel front matter si applica da sola, e `-T` la
sovrascrive al volo.

### Perché i blocchi sono più piccoli di quanto sembri

Nella traduzione l'output è lungo quanto l'input, e in italiano di più: il
tokenizzatore è tarato sull'inglese. Nei 4096 token del contesto devono stare
*insieme* il testo di partenza, l'istruzione e la traduzione. Il blocco utile
risulta quindi circa un terzo della finestra — intorno ai 1600 token, contro
i 3500 che userebbe un riassunto.

È il calcolo che lo strumento fa da sé; `--blocco` lo forza a mano.

### Come si tiene l'allineamento

Un blocco corrisponde a una riga della tabella. Non si chiede al modello di
restituire lo stesso numero di paragrafi che gli è stato dato: a volte ne
restituirebbe uno in più o in meno, e da quel punto le due colonne
slitterebbero per tutto il resto del documento. L'accoppiamento è vero per
costruzione, non per fiducia.

### Pulizia del PDF

È la parte che decide la qualità del risultato. `pdftotext` di un libro
restituisce numeri di pagina, intestazioni ripetute su ogni pagina e parole
spezzate dal trattino di fine riga. Lo strumento scarta le righe che tornano
su più della metà delle pagine, elimina i numeri di pagina isolati, riunisce
le parole spezzate e ricompone i paragrafi frantumati in righe.

Quando un PDF non separa i paragrafi con righe vuote — succede spesso — la
struttura viene ricavata dalla lunghezza delle righe: in un testo impaginato
tutte le righe arrivano al margine destro tranne l'ultima di ogni paragrafo,
quindi una riga corta che termina con un punto segnala una fine di paragrafo.

### Lavoro ripartibile

Ogni blocco tradotto viene scritto subito in una cartella `.parti` accanto
all'output, con l'impronta del testo di partenza. Rilanciando il comando i
blocchi già fatti vengono riusati e il lavoro riprende da dove si era
interrotto; se il PDF o i parametri cambiano, l'impronta non corrisponde più
e quei blocchi vengono ritradotti. Serve perché un racconto sono decine di
minuti e un romanzo sono ore.

Oltre all'HTML viene prodotto un `.jsonl` con una coppia originale/traduzione
per riga, per ricavarne altri formati.

### Quanto ci vuole, davvero

A 33 token/s in lettura e 10 in scrittura, con la traduzione più lunga
dell'originale:

| Testo | Tempo |
| --- | --- |
| 3 blocchi da 150 token (misura reale) | 57 s |
| un racconto da 10.000 parole | ~40 min |
| un romanzo | diverse ore, da fare a riprese |

### La qualità: leggibile, non pubblicabile

La traduzione è comprensibile e scorre, ma la produce un modello da 4
miliardi di parametri. Nella prova su un testo narrativo inglese ha tradotto
«gardener» con «ortolettico», parola che non esiste, e ha prodotto
costruzioni legnose come «essa non se ne è mai andata». Va benissimo come
supporto alla lettura di un testo in lingua originale, o come prima stesura
da rivedere. Non come traduzione finita.

Due limiti strutturali da conoscere:

- **Ogni blocco è tradotto per conto suo**, senza memoria dei precedenti.
  Nomi e termini possono variare da un blocco all'altro: per questo esiste
  `--glossario`, un file con le corrispondenze da tenere fisse.
- **Lo stile può cambiare** tra blocchi distanti, per lo stesso motivo.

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
| oltre ~3.500 token | non ci entra: vedi [La finestra di contesto](#la-finestra-di-contesto) |

Da qui le tre scelte di progetto:

- **Il ragionamento è disattivato per default.** `qwen3.5:4b` è un thinking
  model: lasciato libero produce centinaia di token di ragionamento a 10
  token/s, e una richiesta banale non rientra in cinque minuti. Lo script
  passa `think: false`, e solo se il modello dichiara la capacità
  `thinking`. Con `-t` si riattiva.
- **Non c'è nessun agente.** Un agente rilegge il contesto a ogni passo e ne
  fa cinque o dieci: su questa macchina sono decine di minuti per operazione.
  Qui ogni invocazione è una domanda sola, con una risposta sola.
- **La chiamata passa dall'API HTTP, non da `ollama run`.** Né la finestra di
  contesto né la temperatura sono impostabili da riga di comando, e sono
  esattamente i due parametri che su questo hardware fanno la differenza.

Un modello più grande (8B) andrebbe a circa metà di queste velocità. Su
questo hardware non conviene.

## Limiti da conoscere

- **È un modello da 4 miliardi di parametri.** Riassume, riscrive, traduce,
  estrae dati da un testo che ha davanti. Non ragiona su problemi complessi
  e quando non sa inventa in modo credibile. Va usato per sgrossare, e la
  risposta va riletta.
- **Non ha memoria.** Ogni invocazione è indipendente: non ricorda le
  precedenti. Per un seguito, rimetti nel comando il contesto che serve.
- **Legge al massimo ~3.500 token per volta** (circa 14.000 caratteri). Oltre
  quel limite il testo verrebbe troncato in silenzio, quindi lo script si
  ferma: vedi [La finestra di contesto](#la-finestra-di-contesto).
- **Non impara da te.** I 4,2 miliardi di parametri non cambiano mai usandolo.
  Quello che sembra adattamento è l'effetto del testo che gli passi, non un
  apprendimento: per questo i prompt contano tanto.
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
descrivere foto e screenshot. Ora che la chiamata passa dall'API, basta
aggiungere il campo `images` con il base64 dell'immagine nel corpo costruito
da `chiama_modello()`. È l'estensione più interessante rimasta.

**Risposte JSON garantite.** L'API accetta `"format": "json"`, che costringe
il modello a produrre JSON valido. Il meccanismo del front matter rende
l'aggiunta breve: una nuova chiave riconosciuta in `leggi_prompt()` e un
campo in più nel corpo JSON. Si sposa con `prompts/extract-data.md`, che oggi
si affida solo alle istruzioni.

**Altri parametri per prompt.** Il front matter oggi riconosce solo
`temperature`. `top_p`, `top_k` e `num_predict` seguirebbero lo stesso
percorso: un ramo nel `case` di `leggi_prompt()` e una riga in
`chiama_modello()`.

**Cache delle estrazioni.** Rifare l'OCR dello stesso PDF due volte è tempo
buttato: una cartella `cache/` indicizzata sull'hash del file eviterebbe il
lavoro ripetuto.

Verifica dopo ogni modifica:

```bash
bash -n bin/ai                       # sintassi
./bin/ai -l                          # istruzioni, temperature e modelli
./bin/ai -n -p summary un-file.pdf   # estrazione, stima e contesto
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
