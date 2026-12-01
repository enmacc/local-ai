---
temperature: 0.1
---
Estrai dal testo che segue i dati strutturati e restituiscili in JSON valido.

Campi da cercare, quando presenti:

- `tipo_documento`: che documento è (fattura, contratto, verbale, lettera, ...)
- `data`: data principale del documento, formato AAAA-MM-GG
- `soggetti`: elenco di persone o enti citati
- `importi`: elenco di oggetti `{ "descrizione": ..., "valore": ..., "valuta": ... }`
- `scadenze`: elenco di oggetti `{ "descrizione": ..., "data": ... }`
- `riferimenti`: numeri di protocollo, codici, IBAN, partite IVA

Regole:

- Usa `null` per i campi assenti. Non inventare valori.
- Riporta i numeri come appaiono, senza riformattarli né arrotondarli.
- Rispondi solo con il JSON, senza testo prima o dopo e senza blocco di codice.
