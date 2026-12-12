Questa guida permette ad Andrea di lavorare sulla tesina dal suo computer e pubblicare da GitHub. Servono Git, Docker con il plugin Compose e Python 3 per i test del collector. Per i rilasci si usa l’account GitHub con accesso al repository. L’autenticazione verso Azure è gestita dal workflow tramite OIDC.

## 1. Clonare il repository e creare un branch

```bash
git clone https://github.com/andrealeonardii/tesina-amts.git
cd tesina-amts
git switch main
git pull --ff-only
git switch -c feat/mia-modifica
```

Per una modifica successiva, partire di nuovo da `main` aggiornato e creare un branch con un nome diverso.

## 2. Avviare la dashboard e PostgreSQL in locale

Dalla radice del repository:

```bash
docker compose -f dev/compose.yaml up --build -d
```

Aprire la [dashboard locale](http://127.0.0.1:8766/). Compose avvia Flask e PostgreSQL 16 con due bus simulati. La web app è accessibile solo in loopback e usa un’identità simulata. I container locali lavorano su `amts_dev`. Il database resta nella rete di Compose.

| Per lavorare su | Dove intervenire | Come controllare la modifica |
| --- | --- | --- |
| Mappa, filtri e pagine | `dashboard/web/` | Ricaricare la pagina nel browser. |
| API, stato dei mezzi, storico e prestazioni | `dashboard/app.py`, `fleet.py`, `history.py`, `gtfs_report.py`, `performance.py` | Riavviare il container `dashboard` e aprire la pagina o l’API interessata. |
| Vista della flotta e funzioni dello storico | `dashboard/dashboard_view.sql`, `trip_history.sql`, `performance_history.sql` | Applicare il singolo file a `amts_dev` e controllare il risultato dalla dashboard. |
| Acquisizione, validazione e trasmissione delle posizioni | `aci/collector.py` | Eseguire i test del collector. Verificano, tra l’altro, deduplicazione e timestamp. |

Comandi utili dalla radice del repository:

```bash
# Ricarica il backend Python dopo una modifica
docker compose -f dev/compose.yaml restart dashboard

# Aggiorna i fix simulati, ad esempio dopo che la mappa si è svuotata
docker compose -f dev/compose.yaml exec -T db psql -U postgres -d amts_dev -f /docker-entrypoint-initdb.d/40-fixtures.sql

# Applica una modifica SQL al database locale
docker compose -f dev/compose.yaml exec -T db psql -v ON_ERROR_STOP=1 -U postgres -d amts_dev < dashboard/dashboard_view.sql

# Esegue i test del collector senza interrogare BusOne
python3 -m unittest discover -s aci -p test_collector.py -v

# Ferma l’ambiente di prova conservando il volume locale
docker compose -f dev/compose.yaml down
```

Per modificare una funzione dello storico, sostituire `dashboard/dashboard_view.sql` nell’esempio con il file SQL corrispondente. I bus simulati permettono di provare mappa, API e lettura dello storico. Il collaudo con questi dati mostra il caso di fix disponibili senza una corsa corrispondente nel GTFS.

Per una rapida anteprima del solo frontend, avviare `python3 -m http.server 8766 --bind 127.0.0.1 --directory dashboard/web` con lo stack Compose fermo e aprire la [mappa dimostrativa](http://127.0.0.1:8766/?sample).

## 3. Aprire una pull request

Controllare `git status` e `git diff`. Aggiungere i soli file della modifica, creare il commit e pubblicare il branch. Aprire la pull request verso `main` e indicare come è stata provata.

```bash
git add dashboard/web/app.js
git commit -m "Migliora la mappa della flotta"
git push -u origin feat/mia-modifica
```

L’esempio riguarda una modifica alla mappa. Per altri interventi, usare i file e il nome del branch pertinenti. Configurazioni private, password, token e dati GPS di esercizio restano fuori dai commit.

## 4. Pubblicare da GitHub Actions

I rilasci usano il codice presente su `main`. Aprire la scheda [Actions](https://github.com/andrealeonardii/tesina-amts/actions) e controllare il commit indicato nell’esecuzione.

| Componente | Workflow | Come parte |
| --- | --- | --- |
| Frontend e backend Flask | [Deploy dashboard Azure](https://github.com/andrealeonardii/tesina-amts/actions/workflows/deploy-dashboard.yml) | Automatico al merge su `main`. |
| Vista e funzioni PostgreSQL della dashboard | [Deploy SQL della dashboard](https://github.com/andrealeonardii/tesina-amts/actions/workflows/deploy-database.yml) | Manuale da **Run workflow**. |
| Collector Python | [Deploy collector AMTS](https://github.com/andrealeonardii/tesina-amts/actions/workflows/deploy-collector.yml) | Manuale da **Run workflow**. |

### Dashboard

1. Dopo il merge, aprire **Deploy dashboard Azure** e attendere che build e deploy risultino riusciti.
2. Il job verifica la revisione pubblicata su App Service. Aprire la [dashboard online](https://tesina-amts-9697a6a2.azurewebsites.net/) con l’account Microsoft autorizzato e controllare la funzione modificata.

### Database

1. Aprire **Deploy SQL della dashboard** → **Run workflow**. Selezionare **main**, scegliere `validate` e avviare. Il job prova le tre definizioni SQL e chiude la transazione con rollback.
2. Se la validazione è riuscita, ripetere sullo stesso `main` con `apply`. Il job applica vista e funzioni in una sola transazione.
3. Controllare il messaggio **Modifiche della dashboard applicate** e aprire la pagina interessata. Le operazioni sulle tabelle o sui dati grezzi di ThingsBoard seguono una procedura separata.

Se un backend richiede nuove funzioni SQL, pubblicare prima una modifica SQL compatibile con il backend in uso, eseguire il rilascio del database e poi unire la modifica al backend. Il suo deploy parte appena la pull request viene unita.

### Collector

1. Aprire **Deploy collector AMTS** → **Run workflow**. Selezionare **main** e `validate`. Il job verifica i test e la configurazione del gruppo Azure.
2. Se la validazione è riuscita, avviare `apply` sullo stesso commit. L’aggiornamento riavvia brevemente anche ThingsBoard e Caddy, che condividono il gruppo con il collector.
3. Controllare **Collector aggiornato e collegato a ThingsBoard** e la revisione nei log del job. Sulla dashboard verificare l’arrivo di nuove posizioni quando il feed AMTS è disponibile.

### Se un rilascio fallisce

Aprire il passaggio rosso del job e correggere il problema su un branch. Per ripristinare dashboard o collector, riportare su `main` la versione precedente con un revert. Per il collector eseguire poi di nuovo **Deploy collector AMTS** con `apply`. Per SQL, provare con `validate` anche la correzione o la migrazione di ripristino prima di applicarla.

## Modificare la wiki

Si può usare **Edit** nella scheda Wiki oppure il checkout Git separato.

```bash
git clone https://github.com/andrealeonardii/tesina-amts.wiki.git
cd tesina-amts.wiki
git pull --ff-only
```

Committare i cambiamenti alle pagine Markdown e fare push sul branch predefinito della wiki.

[Architettura distribuita](Architettura) · [Dati e collaudo](Dati-e-collaudo) · [README del repository](https://github.com/andrealeonardii/tesina-amts#sviluppo-con-backend-e-database-di-prova)
