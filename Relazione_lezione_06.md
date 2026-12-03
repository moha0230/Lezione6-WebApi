# LEZIONE 06 – WEB APPLICATION & WEB API

## Relazione di laboratorio – Docker/Webapp, Esercitazione 2

### 1. Obiettivo dell'esercitazione

L'obiettivo dell'esercitazione è comprendere il funzionamento di una web application, analizzare la comunicazione tra frontend e backend tramite richieste HTTP e utilizzare Docker per containerizzare entrambe le componenti dell'applicazione.

Il progetto utilizzato è SomeBankingApp, fornito dal docente.

### 2. Architettura dell'applicazione

L'applicazione è composta da tre elementi principali:

- **Frontend:** Angular 20.3, responsabile dell'interfaccia utente.
- **Backend:** FastAPI, responsabile della logica applicativa e della gestione delle richieste HTTP.
- **Database:** SQLite, utilizzato per memorizzare utenti, conti bancari, carte e transazioni.

La comunicazione tra frontend e backend avviene tramite HTTP e dati in formato JSON.

### 3. Configurazione del backend

È stato creato un ambiente virtuale Python per isolare le dipendenze del progetto.

Sono state installate le librerie necessarie, tra cui FastAPI, SQLAlchemy e Uvicorn.

Il backend è stato avviato sulla porta 8000.

La documentazione interattiva Swagger è accessibile all'indirizzo:

http://127.0.0.1:8000/docs

### 4. Configurazione del frontend

Le dipendenze Angular sono state installate mediante il comando `npm ci`.

Successivamente, l'applicazione è stata avviata mediante `npm start`.

Il frontend è accessibile all'indirizzo:

http://localhost:4200

### 5. Analisi degli endpoint

| Metodo | Endpoint | Funzionalità |
|---|---|---|
| POST | /users/ | Creazione utente |
| GET | /accounts/{iban} | Consultazione saldo |
| POST | /transfers/iban | Bonifico bancario |
| POST | /cards/issue | Emissione carta |
| POST | /cards/recharge | Ricarica carta |
| POST | /cards/pay | Pagamento con carta |
| GET | /transactions/audit | Consultazione transazioni |

### 6. Test delle funzionalità bancarie

Sono state verificate le principali funzionalità dell'applicazione attraverso operazioni simulate.

| Operazione | Importo | Risultato |
|---|---:|---|
| Creazione utenti | — | Riuscita |
| Bonifico bancario | $150 | Riuscito |
| Emissione carta | — | Riuscita |
| Ricarica carta | $185 | Riuscita |
| Pagamento presso Amazon | $50 | Riuscito |

Il bonifico è stato effettuato dal conto di Mario Rossi verso il conto di Junio Njoya.

Dopo le operazioni, il saldo del conto di Mario Rossi era pari a $665, il saldo del conto di Junio Njoya era pari a $1150 e il saldo residuo della carta era pari a $135.

I risultati sono stati verificati direttamente nel database SQLite.

### 7. Analisi della comunicazione HTTP

Attraverso gli strumenti di sviluppo del browser Microsoft Edge, nella sezione Network, è stata analizzata la richiesta:

`GET /transactions/audit`

Risultati osservati:

- Status code: 200 OK.
- Content-Type: application/json.
- Tempo complessivo della richiesta osservata: 65,52 ms.
- Risposta contenente le tre transazioni effettuate.

È stato inoltre osservato un codice HTTP 400 Bad Request durante una richiesta di pagamento non riuscita.

### 8. Dockerizzazione del backend

È stato creato un Dockerfile utilizzando l'immagine di base `python:3.14-slim`.

Il Dockerfile installa le dipendenze, copia il codice sorgente e avvia FastAPI sulla porta 8000.

L'immagine è stata costruita mediante:

`docker build -t banking-backend:v1 .`

Il container è stato denominato `banking-container`.

Il corretto funzionamento è stato verificato mediante i comandi `docker ps`, `docker logs` e l'accesso a Swagger.

### 9. Persistenza del database

Prima della dockerizzazione è stata effettuata una copia di sicurezza del database SQLite.

È stato configurato un bind mount tra il file `backend/bank.db` presente sul computer e il percorso `/app/bank.db` all'interno del container.

Il comando `docker inspect` ha confermato il tipo di montaggio bind e l'accesso in lettura e scrittura.

Dopo il riavvio del container, le transazioni precedenti risultavano ancora disponibili.

### 10. Dockerizzazione del frontend

È stato creato un secondo Dockerfile utilizzando l'immagine `node:22-slim`.

Il Dockerfile installa le dipendenze con `npm ci` e avvia Angular sulla porta 4200.

È stato inoltre creato un file `.dockerignore` per escludere i file e le directory non necessari.

L'immagine è stata costruita mediante:

`docker build -t banking-frontend:v1 .`

Il container è stato denominato `banking-frontend`.

### 11. Configurazione della rete Docker

È stata creata una rete Docker dedicata:

`docker network create banking-network`

Entrambi i container sono stati collegati alla rete.

| Container | Porta pubblicata |
|---|---:|
| banking-frontend | 4200 |
| banking-container | 8000 |

Il comando `docker network inspect` ha confermato la presenza di entrambi i container nella stessa rete.

È stato inoltre eseguito un test HTTP dal container frontend verso il backend utilizzando il nome del container come hostname.

Il browser continua a utilizzare le porte pubblicate sull'host, mentre la rete Docker permette anche la comunicazione diretta tra i container.

### 12. Conclusioni

L'esercitazione ha permesso di comprendere concretamente la separazione tra frontend, backend e database, il funzionamento delle Web API e lo scambio di dati mediante HTTP e JSON.

Entrambe le componenti dell'applicazione sono state containerizzate e collegate a una rete Docker dedicata.

È stata verificata la conservazione dei dati dopo il riavvio del container backend.

L'applicazione rappresenta un ambiente dimostrativo e didattico, non un sistema bancario destinato alla produzione.

**Riferimento:** Marco Menapace, Strumenti di Sviluppo Software – Web Application & WebApi, Lezione 06, Esercitazione 2, pp. 35–37.
