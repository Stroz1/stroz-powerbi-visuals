# Grafiche SVG per KPI in Power BI

Misure DAX da copiare e incollare che disegnano piccole grafiche SVG (barre di avanzamento, bullet, sparkline, icone di stato, gauge…) dentro tabelle e matrici di Power BI. Nessun visual personalizzato, nessun componente aggiuntivo, nessun servizio esterno.

English: [README.md](README.md) · Guide: [Guida rapida](docs/getting-started.it.md) · [Principi di design](docs/design-principles.md)

> Stato: v0.1. Le grafiche sono progettate e con anteprima; prova le misure nel tuo Power BI Desktop e apri una issue se il risultato è diverso.

## La libreria

Vedi la tabella con le anteprime in [README.md](README.md#the-library): le 20 grafiche sono le stesse: barra di avanzamento, bullet, KPI + sparkline, mini colonne, stato, badge di variazione, gauge, dumbbell, barra impilata, anello, vittoria/perdita, striscia heatmap, lollipop, barra intervallo, waterfall, waffle, pittogramma, istogramma, box plot, barra a tacche.

## In 30 secondi
1. Definisci tre misure di base: `[Value]`, `[Target]`, `[Previous]`.
2. Incolla un `measure.dax` come nuova misura.
3. Imposta *Categoria di dati* su **URL immagine**.
4. Trascinala in una tabella o matrice.

Guida completa con dati di esempio: [docs/getting-started.it.md](docs/getting-started.it.md).

## Licenza
[MIT](LICENSE) © Daniele Strozzieri. Usa, modifica e condividi liberamente: mantieni solo l'avviso di copyright.
