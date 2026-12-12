La tesina usa un’**architettura distribuita**. Raccolta, ingestione, persistenza e consultazione hanno responsabilità distinte e comunicano tramite HTTPS, MQTT e SQL. Il browser accede alla dashboard tramite HTTPS.

## Flusso e confini di esecuzione

```mermaid
flowchart LR
    RT["BusOne · posizioni AMTS"]
    GTFS["AMTS · GTFS statico"]
    subgraph ACI["Azure Container Instances"]
        Collector["Collector Python"]
        TB["ThingsBoard CE"]
        Proxy["Caddy · proxy HTTPS"]
    end
    DB[("Azure PostgreSQL")]
    Web["Azure App Service · Flask"]
    UI["Browser · dashboard Leaflet"]

    RT -->|"posizioni GTFS-RT via HTTPS"| Collector
    Collector -->|"telemetria MQTT · QoS 1"| TB
    TB -->|"scrittura SQL su TLS"| DB
    DB -->|"lettura tramite viste e funzioni"| Web
    GTFS -.->|"import di orari, fermate e tracciati"| Web
    Web -->|"pagine e API JSON via HTTPS · Entra"| UI
    Proxy -->|"interfaccia ThingsBoard su loopback"| TB

    classDef data fill:#e8f4ec,stroke:#146340,color:#172e29
    class DB,Web data
```

| Componente | Responsabilità |
| --- | --- |
| BusOne e Open Data AMTS | BusOne fornisce i fix GPS. Il GTFS statico AMTS fornisce calendario, orari, fermate e geometrie previste. |
| Collector Python | Interroga il feed, scarta i fix troppo vecchi o non validi, deduplica i timestamp già pubblicati e invia le misure al gateway MQTT. |
| ThingsBoard CE | Rappresenta ciascun bus come dispositivo e scrive i punti GPS in PostgreSQL conservando il timestamp della misura. Caddy serve la sua interfaccia web in HTTPS. |
| Azure PostgreSQL | Conserva lo storico fuori dai container. Il ruolo della web app legge solo le viste e le funzioni dedicate alla dashboard. |
| Azure App Service | Ospita Flask e i file del frontend, prepara le API JSON, confronta GPS e GTFS e serve la dashboard dopo il login Microsoft Entra. |
| Browser | Usa Leaflet per visualizzare posizioni, percorsi e rallentamenti. L’utente accede a ThingsBoard separatamente per consultare i dispositivi assegnati. |

## Separazione dei componenti

- Il collector e ThingsBoard girano in due container nello stesso gruppo Azure. MQTT usa la rete di loopback del gruppo. I due container condividono il ciclo di vita del gruppo.
- App Service ha un deployment separato dal gruppo ACI. Una modifica alla mappa o agli indicatori può essere pubblicata senza riavviare la raccolta.
- PostgreSQL è un servizio gestito separato. Lo storico rimane disponibile durante un riavvio del frontend, del backend web o dei container.
- La dashboard usa un solo servizio Flask per pagine, API e analisi. I servizi del sistema condividono PostgreSQL, che è una dipendenza comune.
- La raccolta e la consultazione girano in Azure e funzionano con i server domestici spenti.

## Comportamento in caso di interruzione

| Evento | Effetto osservabile |
| --- | --- |
| Il feed BusOne smette di aggiornarsi | Il collector riprova automaticamente. Dopo la finestra dei fix recenti la mappa si svuota. Il collaudo resta consultabile finché la sua finestra include dati archiviati. |
| Si riavvia App Service | La dashboard può essere temporaneamente indisponibile. Il collector continua a inviare telemetria a ThingsBoard. |
| Si interrompe l’accesso a PostgreSQL | La scrittura di ThingsBoard e le letture della dashboard dipendono dal ripristino del database o della connettività. |

Fonti tecniche. [Feed BusOne AMTS](https://proxy.busone.app/amts/) · [Open Data AMTS](https://www.amts.ct.it/open-data) · [API MQTT Gateway di ThingsBoard](https://thingsboard.io/docs/reference/gateway-api/telemetry/)
