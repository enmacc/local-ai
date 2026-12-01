# Esempi

Tre casi reali, eseguibili così come sono. Gli input sono inventati: nessun
dato personale, perché questo repository è pubblico.

Gli output riportati qui sotto sono quelli **effettivamente prodotti** da
`qwen3.5:4b` su questo portatile, errori compresi. Non sono ripuliti: servono
a farsi un'idea onesta di cosa aspettarsi.

I tempi includono il caricamento del modello in memoria.

## 1. Riassumere un verbale

```bash
ai -p summary nota-riunione.md
```

36 secondi, temperatura lasciata al valore del modello. Output:

```text
*   È stata votata la sostituzione della caldaia centralizzata affidandola
    all'impresa Bianchi Termotecnica per un importo di 16.200 euro IVA
    inclusa, con installazione programmata entro il 30 giugno 2026.
*   Il tecnico incaricato per le infiltrazioni nel garage consegnerà la
    relazione entro il 10 aprile 2026, per poi convocare un'assemblea
    straordinaria senza approvazione di spesa in questa sede.
*   Il rendiconto 2025 chiude con un avanzo di 1.230 euro stato destinato al
    fondo riserva anziché distribuito, approvato all'unanimità.
*   La rata straordinaria per la caldaia di 1.350 euro per unità deve essere
    versata in due tranche: prima entro il 31 maggio 2026 e seconda entro il
    30 settembre 2026.
*   L'assemblea condominiale di Via dei Tigli 12 ha avuto sede il 14 marzo
    2026 con la presenza di 7 condomini su 12, chiudendosi alle 20:15.
```

Date, importi e delibere sono corretti. Resta qualche sgrammaticatura
(«avanzo di 1.230 euro stato destinato», «ha avuto sede»).

**La cosa più istruttiva di questo esempio non si vede nell'output.** In
un'esecuzione precedente, con lo stesso comando e lo stesso file, il modello
aveva scritto che la delibera era stata presa «a maggior costo complessivo
rispetto a Rossi Impianti» — l'opposto di quello che il verbale sostiene, cioè
che Bianchi conviene perché include la manutenzione già pagata a parte.

Due lezioni in una: il modello può capovolgere un ragionamento mantenendo
una forma impeccabile, e **a temperatura alta due esecuzioni identiche danno
risultati diversi**. Un riassunto che leggi oggi potrebbe non essere quello
che ottieni domani.

## 2. Estrarre dati da un PDF

```bash
ai -p extract-data fattura-demo.pdf
```

86 secondi. Questo prompt dichiara `temperature: 0.1` nel suo front matter.
Output (JSON valido, qui accorciato):

```json
{
  "tipo_documento": "fattura",
  "data": "2026-04-22",
  "soggetti": [
    { "nome": "Bianchi Termotecnica S.r.l.", "partita_iva": "IT01234567890" },
    { "nome": "Condominio Via dei Tigli 12", "codice_fiscale": "90012345678" }
  ],
  "importi": [
    { "descrizione": "Fornitura caldaia a condensazione 35 kW", "valore": "9.400,00", "valuta": "EUR" },
    { "descrizione": "TOTALE DOVUTO", "valore": "15.675,00", "valuta": "EUR" }
  ],
  "scadenze": [
    { "descrizione": "Pagamento", "data": "2026-05-22" },
    { "descrizione": "Primo acconto", "data": "2026-03-31" }
  ],
  "riferimenti": ["2026/0147", "IT01234567890", "bonifico bancario"]
}
```

Il caso che funziona meglio dei tre: tutti gli importi esatti, nessun numero
inventato, date normalizzate in ISO, e ha pescato anche l'acconto nascosto
nell'ultima riga del documento.

**La temperatura bassa mantiene la promessa, ma non quella che si spera.**
Due esecuzioni consecutive hanno prodotto un output identico byte per byte:
il risultato è *ripetibile*, e questo è ciò che serve quando l'output va in
pipe verso un altro comando. Non è però diventato più *corretto*: come nelle
esecuzioni a temperatura alta, mette in `importi` sia le voci di dettaglio
sia i totali (imponibile, IVA, totale dovuto), e tra i `riferimenti` infila
«bonifico bancario», che è una modalità di pagamento, non un codice.

Ripetibilità e correttezza sono due cose diverse: la prima la regola la
temperatura, la seconda dipende dal modello.

Per incatenarlo ad altri comandi:

```bash
ai -p extract-data fattura-demo.pdf | jq -r '.scadenze[].data'
```

## 3. Correggere un testo

```bash
cat testo-con-errori.md | ai -p proofread
```

25 secondi, `temperature: 0.2` dichiarata nel prompt. Ha corretto **tutti e
otto** gli errori di ortografia: `pò` → `po'`, `sopratutto` → `soprattutto`,
`spenge` → `spegne`, `gia` → `già`, `pero` → `però`,
`probabbile` → `probabile`, `disponibilita` → `disponibilità`, e i due `e`
verbali in `è`.

Vale la pena notarlo: a temperatura predefinita, nelle prove precedenti,
«il proiettore si spenge» restava invariato. Su un compito meccanico come
questo, la temperatura bassa non serve solo alla ripetibilità — aiuta anche
a non distrarsi.

Due vincoli del prompt restano però violati:

- **Il tono cambia**, nonostante l'istruzione lo vieti: «Vi chiederei di
  verificare» è diventato «Vi chiederò di verificare», che significa un'altra
  cosa. E «Gentile ufficio tecnico» è diventato «Gentile Ufficio Tecnico».
- **Le righe vengono riunite**, perdendo l'andata a capo manuale del
  Markdown.

Per vedere esattamente cosa ha toccato, invece di rileggere tutto:

```bash
cat testo-con-errori.md | ai -p proofread > corretto.md
diff testo-con-errori.md corretto.md
```

## Cosa insegnano

Lo schema che emerge dai tre casi è coerente:

| Compito | Affidabilità |
| --- | --- |
| estrarre dati espliciti dal testo | buona |
| riportare numeri e date | buona, verificabile a colpo d'occhio |
| correggere errori di forma | buona a temperatura bassa |
| rispettare vincoli di formato e tono | discontinua |
| sintetizzare un ragionamento | da controllare sempre |

Più il compito è meccanico, più il risultato tiene. Dove serve capire *perché*
una cosa è stata decisa, il modello da 4 miliardi di parametri produce frasi
plausibili che possono dire il contrario del documento.

Sulla temperatura, la regola che si ricava da questi tre casi: bassa per
estrarre e correggere, dove conta ottenere sempre la stessa cosa; lasciata
al valore del modello per riformulare e riassumere, dove la varietà non è un
difetto. Si cambia con `-T`, o nel front matter del prompt.

Da cui la regola pratica generale: usalo per sgrossare e per trovare le cose,
non per decidere. E quando conta, `diff` contro l'originale.
