## Dati osservati e dati previsti

| Dato | Origine | Uso |
| --- | --- | --- |
| Matricola, coordinate e istante GPS | Posizioni in tempo reale AMTS tramite BusOne | Mappa, traccia osservata e ricostruzione delle soste. |
| Identificativi di linea e corsa | Feed in tempo reale, quando disponibili | Abbinamento a tracciato, fermate e orari GTFS. |
| Orari, fermate, geometrie e calendario | GTFS statico AMTS | Riferimento per la corsa prevista e per i confronti. |
| Modello e alimentazione | Documenti pubblici riferibili alla matricola | Scheda mezzo e filtri. I campi senza una fonte sufficiente risultano da verificare. |

La posizione conserva l’istante originale del GPS. La mappa usa le posizioni degli ultimi cinque minuti e indica i dati come non recenti oltre circa due minuti. In assenza dell’identificativo corsa, il sistema può mostrare una traccia recente, con copertura esplicitata nella scheda.

## Collaudo per autobus

Il collaudo cerca corse confrontabili nelle ultime 24 ore. Per ciascuna usa il primo fix rilevabile entro 35 metri dalla fermata e il primo fix esterno successivo. Gli eventi sono stimati solo dove la sequenza di fix li rende osservabili. La tabella riporta scarto dall’orario previsto, copertura e percorso, ed è esportabile in CSV.

## Puntualità e rallentamenti della rete

- **Puntualità per linea e fascia di due ore.** Numero di passaggi confrontabili, quota entro ±5 minuti e scarto mediano. Lo scarto negativo indica anticipo.
- **Rallentamento ricorrente.** Nella stessa fascia si richiedono almeno tre passaggi misurabili sul tratto tra due fermate consecutive. Almeno due autobus distinti devono superare il proprio tempo previsto di almeno 45 secondi e del 25%.
- **Possibile deviazione.** Almeno quattro fix della stessa corsa risultano oltre 120 metri dal tracciato per almeno due minuti.
- **Sosta nel piazzale Rimessa 8.** Almeno quattro posizioni stabili nel perimetro del piazzale per almeno tre minuti. L’attività svolta resta da verificare.

Per la relazione confrontare più giorni effettivamente coperti, distinguendo feriali e fine settimana. Riportare numerosità e buchi del feed insieme agli indicatori. La pagina online riepiloga 24 ore, mentre l’archivio PostgreSQL consente analisi su intervalli più lunghi.

Per attribuire un rallentamento a un ingorgo servono misure stradali indipendenti. Per confermare erogazione o ricarica servono registri dell’impianto associati alla matricola.

Fonti. [Open Data AMTS](https://www.amts.ct.it/open-data) · [Rimessa 8, capitolato AMTS](https://www.amts.ct.it/bandi/4._Capitolato_Progettazione_Potenziamento_Fotovoltaico_R8_rev_24102025.pdf#page=2) · [Piazzale su OpenStreetMap](https://www.openstreetmap.org/way/41979236)
