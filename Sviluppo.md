## Componenti del progetto

| Area | File e responsabilità |
| --- | --- |
| Raccolta e infrastruttura ACI | `aci/collector.py` elabora il feed e pubblica su MQTT. I modelli Bicep definiscono container e PostgreSQL. |
| Dashboard | `dashboard/app.py` serve pagine e API. `dashboard/web/` contiene frontend, mappa e filtri. |
| Analisi e dati | `dashboard/fleet.py`, `history.py`, `gtfs_report.py` e `performance.py` classificano, ricostruiscono e aggregano i dati. I file SQL definiscono l’accesso in lettura alle posizioni e allo storico. |
| Dati statici | Le geometrie e gli orari derivano dal GTFS AMTS. Il catalogo mezzi mantiene l’origine documentale dei dati. |

I percorsi indicano l’organizzazione del progetto in uso. Il repository del codice è appena creato e l’importazione dei sorgenti va concordata con chi collabora.

## Collaborare su GitHub

Il repository del codice si clona così.

```bash
git clone https://github.com/andrealeonardii/tesina-amts.git
```

Dopo l’importazione iniziale, lavorare su un branch, verificare la modifica localmente e aprire una pull request verso il branch principale. Per una modifica alla pipeline verificare importazione, deduplicazione e timestamp delle posizioni. Per la web app verificare autenticazione, pagina interessata, caso senza dati e lettura dello storico.

La wiki ha un repository Git separato. Le pagine sono file Markdown. Si possono modificare dalla scheda **Wiki** oppure aggiornare nel checkout dedicato.

```bash
git clone https://github.com/andrealeonardii/tesina-amts.wiki.git
cd tesina-amts.wiki
git pull --ff-only
```

Committare i cambiamenti sulle pagine e fare push sul branch predefinito della wiki. I segreti e i parametri riservati si gestiscono tramite configurazione privata di Azure e del runtime.

[Repository del progetto](https://github.com/andrealeonardii/tesina-amts) · [Modificare una wiki GitHub](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)
