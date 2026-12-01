# Esempi

Tre casi reali, eseguibili così come sono. Gli input sono inventati: nessun
dato personale, perché questo repository è pubblico.

Gli output riportati qui sotto sono quelli **effettivamente prodotti** da
`qwen3.5:4b` su questo portatile, errori compresi. Non sono ripuliti: servono
a farsi un'idea onesta di cosa aspettarsi. Rieseguendo i comandi il testo
sarà diverso — il modello non è deterministico.

I tempi includono il caricamento del modello in memoria.

## 1. Riassumere un verbale

```bash
ai -p summary nota-riunione.md
```

46 secondi. Output:

```text
*   La caldaia centralizzata, alla diciottesima stagione, dovrà essere
    sostituita entro il 30 giugno 2026 con intervento di Bianchi
    Termotecnica (16.200 euro + 5 anni manutenzione) dopo deliberazione a
    maggior costo complessivo rispetto a Rossi Impianti; la rata
    straordinaria è fissata a 1.350 euro per unità, da versare in due
    tranche tra il 31 maggio e il 30 settembre 2026.
*   Per le infiltrazioni nel garage il tecnico consegnerà la relazione entro
    il 10 aprile 2026 per convocare un'assemblea straordinaria, senza
    approvazione di spese in questa seduta.
*   Il rendiconto 2025 chiude con avanzo di 1.230 euro che viene destinato al
    fondo riserva all'unanimità invece della distribuzione.
```

Date e importi sono tutti corretti. **Ma c'è un errore di sostanza**: il
verbale dice che Bianchi conviene *di meno in apparenza e di più nei fatti*,
perché include la manutenzione che oggi si paga a parte; il riassunto lo
capovolge in «a maggior costo complessivo». Un numero sbagliato si vede, un
ragionamento invertito no.

## 2. Estrarre dati da un PDF

```bash
ai -p extract-data fattura-demo.pdf
```

81 secondi. Output (JSON valido, qui accorciato):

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
    { "descrizione": "Data scadenza pagamento", "data": "2026-05-22" },
    { "descrizione": "Primo acconto dovuto entro", "data": "2026-03-31" }
  ],
  "riferimenti": ["2026/0147", "IT01234567890", "14 marzo 2026"]
}
```

Il caso che funziona meglio dei tre: tutti gli importi esatti, nessun numero
inventato, date normalizzate in ISO, e ha pescato anche l'acconto nascosto
nell'ultima riga del documento. Due imprecisioni: in `importi` mette sulla
stessa lista le voci di dettaglio e i totali (imponibile, IVA, totale), e tra
i `riferimenti` infila una data, che non è un codice.

Per incatenarlo ad altri comandi conviene passare da `jq`:

```bash
ai -p extract-data fattura-demo.pdf | jq -r '.scadenze[].data'
```

## 3. Correggere un testo

```bash
cat testo-con-errori.md | ai -p proofread
```

25 secondi. Ha corretto sette errori su otto: `pò` → `po'`,
`sopratutto` → `soprattutto`, `gia` → `già`, `pero` → `però`,
`probabbile` → `probabile`, `disponibilita` → `disponibilità`, e due `e`
verbali in `è`.

Tre cose da sapere, tutte visibili nel confronto con l'originale:

- **Ha lasciato un errore**: «il proiettore si spenge» resta tale, dove
  andrebbe «si spegne».
- **Ha cambiato il tono**, nonostante il prompt lo vietasse: «Vi chiederei di
  verificare» è diventato «Vi chiedo di verificare».
- **Ha riunito le righe**, perdendo l'andata a capo manuale del Markdown.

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
| correggere errori di forma | buona ma incompleta |
| rispettare vincoli di formato e tono | discontinua |
| sintetizzare un ragionamento | da controllare sempre |

Più il compito è meccanico, più il risultato tiene. Dove serve capire *perché*
una cosa è stata decisa, il modello da 4 miliardi di parametri produce frasi
plausibili che possono dire il contrario del documento.

Da cui la regola pratica: usalo per sgrossare e per trovare le cose, non per
decidere. E quando conta, `diff` contro l'originale.
