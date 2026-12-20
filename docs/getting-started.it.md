# Guida rapida

Dieci minuti per passare da zero al primo KPI in SVG dentro una tabella Power BI.

## 1. Carica i dati di esempio (facoltativo)
`Home > Recupera dati > Testo/CSV` e apri `sample-data/sample-sales.csv`. Imposta `Month` come *Data*.
Tutti i numeri sono fittizi.

## 2. Crea una tabella delle date
`Modellazione > Nuova tabella`, poi:

```dax
Date =
ADDCOLUMNS (
    CALENDAR ( DATE ( 2024, 1, 1 ), DATE ( 2025, 12, 31 ) ),
    "MonthStart", DATE ( YEAR ( [Date] ), MONTH ( [Date] ), 1 )
)
```
Contrassegnala come tabella delle date e collega `Date[Date]` a `sample-sales[Month]`.
Il tuo modello ha già una tabella delle date: ti basta aggiungere la colonna `MonthStart`.

## 3. Crea le tre misure di base
Tutte le misure SVG leggono solo questi tre nomi. Collegali ai tuoi dati e hai finito.

```dax
Value    = SUM ( 'sample-sales'[Revenue] )
Target   = SUM ( 'sample-sales'[Target] )
Previous = CALCULATE ( [Value], DATEADD ( 'Date'[Date], -12, MONTH ) )
```
(Il dumbbell confronta le righe tra loro: sostituisci `'Dim'[Name]` con il tuo campo, per esempio `'sample-sales'[Category]`.)

## 4. Aggiungi una misura SVG
1. Apri `visuals/01-progress-bar/measure.dax` e copia tutto.
2. `Modellazione > Nuova misura`, incolla, premi Invio.
3. Con la misura selezionata: `Strumenti misura > Categoria di dati > URL immagine`.
   **È questo passaggio che trasforma il testo in immagine.**

## 5. Usala in una tabella o matrice
1. Inserisci una *Tabella* (o *Matrice*), aggiungi un campo categoria e le misure di base.
2. Aggiungi la misura SVG ai valori: vedrai un'immagine, non del testo.
3. `Formato > Elementi cella`: imposta *Altezza immagine* perché la grafica sia visibile per intero (la dimensione è scritta in cima a ogni file `.dax`).
4. Tieni il numero accanto alla grafica: l'immagine serve a leggere in fretta, il numero alla precisione e ai lettori di schermo.

## Campi aggiuntivi richiesti da alcune grafiche
| Grafica | Serve in più |
|---|---|
| 3, 4, 11, 12 | tabella delle date con colonna `MonthStart` |
| 8, 13, 15 | una dimensione da confrontare tra le righe, sostituisci `'Dim'[Name]` |
| 9 | una tabella `'Seg'` con i segmenti, `'Seg'[Name]` |
| 14 | altre due misure: `[Low]` e `[High]` |
| 18 | una tabella `'Bin'` e la misura di appoggio `[Items In Bin]` (scritte in cima al file `.dax`) |
| 19 | una dimensione, sostituisci `'Dim'[Name]` |

## Consigli
- **Separatore decimale.** Ogni numero passa da `FORMAT ( ..., "0.0", "en-US" )`. Non togliere `"en-US"`: con la virgola decimale l'SVG si rompe.
- **Colori.** In un data URI `#` si scrive `%23`. Cambia i valori esadecimali, tieni `%23`.
- **Temi scuri.** Sostituisci il colore scuro del testo `%231B2430` con uno chiaro e le tracce chiare `%23E3E8EE` con un grigio scuro.
- **Caratteri speciali.** Se inserisci testo tuo nell'SVG, evita `&` e `<` (oppure scrivi `&amp;` e `&lt;`).
- **Limite di lunghezza.** Una stringa DAX contiene circa 32.000 caratteri: queste misure ne usano molti meno.
- **Dove funziona.** Tabelle e matrici. Negli altri visual dipende dalla versione di Power BI: prova prima di fidarti.

## Problemi comuni
| Sintomo | Causa |
|---|---|
| Testo lungo invece dell'immagine | Categoria di dati non impostata su *URL immagine* |
| Immagine tagliata | *Altezza immagine* troppo piccola |
| Cella vuota | `[Target]` o `[Previous]` vuoto o zero (voluto: niente grafiche inventate) |
| Righe non confrontabili | Scala per riga: usa il modello a scala condivisa del dumbbell |
