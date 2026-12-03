# Simple Banking Application

This project contains a FastAPI banking API and an Angular frontend. The frontend calls the API at `http://127.0.0.1:8000`.

## Requirements

- Python 3.10 or later
- Node.js and npm (for the frontend)

## Run the application

Start the backend and frontend in separate terminals.

### 1. Start the backend

From the `backend` directory, create and activate a virtual environment, then install the API dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install fastapi sqlalchemy uvicorn
```

If PowerShell prevents activation, use the virtual environment's interpreter directly for the install and launch commands:

```powershell
.\.venv\Scripts\python.exe -m pip install fastapi sqlalchemy uvicorn
.\.venv\Scripts\python.exe -m uvicorn main:app --reload
```

Otherwise, with the environment activated, launch the API:

```powershell
python -m uvicorn main:app --reload
```

The API is available at `http://127.0.0.1:8000`. Interactive API documentation is at `http://127.0.0.1:8000/docs`.

The SQLite database is stored in `backend/bank.db`. If it does not exist, the application creates it on startup.

### 2. Start the frontend

In a second terminal, change to `frontend/SomeBankingFrontend` and install the dependencies:

```powershell
npm ci
npm start
```

Open `http://localhost:4200` in your browser. The backend allows requests from this local frontend origin.

## Backend deployment via Docker

For local development, the FastAPI CLI command from the `backend` directory is:

```powershell
fastapi dev main.py --host 127.0.0.1 --port 8000
```

For deployment via Docker, use this command inside the container instead, with its working directory set to the directory containing `main.py`:

```text
fastapi run main.py --host 0.0.0.0 --port 8000
```

Install `fastapi[standard]` in the image to provide the FastAPI CLI, along with the backend's other dependencies. Unlike `fastapi dev`, `fastapi run` does not enable development auto-reload. Binding to `0.0.0.0` makes the API reachable outside the container; publish the port with `docker run -p 127.0.0.1:8000:8000 <image-name>` to access it at `http://localhost:8000`.

## Notes

This application is a demonstration backend, not a production banking system. It uses a local SQLite database and includes a starter balance when creating a user.
## Esercitazione 2 – Dockerizzazione completa

Entrambe le componenti dell'applicazione sono state containerizzate e collegate alla rete Docker `banking-network`.

### Costruzione delle immagini Docker

Dalla directory principale del progetto:

```powershell
docker build -t banking-backend:v1 ./backend
docker build -t banking-frontend:v1 ./frontend
```

### Creazione della rete Docker

```powershell
docker network create banking-network
```

### Avvio dei container

```powershell
docker run -d --name banking-container --network banking-network -p 127.0.0.1:8000:8000 banking-backend:v1
```

```powershell
docker run -d --name banking-frontend --network banking-network -p 127.0.0.1:4200:4200 banking-frontend:v1
```

### Accesso all'applicazione

- Frontend Angular: http://localhost:4200
- Backend FastAPI: http://127.0.0.1:8000
- Documentazione Swagger: http://127.0.0.1:8000/docs

### Verifica del funzionamento

```powershell
docker ps
docker network inspect banking-network
docker logs banking-container
```

### Risultati dell'esercitazione

- Creazione degli utenti e dei conti bancari.
- Bonifico bancario di 150 dollari.
- Emissione di una carta ricaricabile.
- Ricarica della carta di 185 dollari.
- Pagamento simulato di 50 dollari.
- Analisi delle richieste HTTP tramite DevTools.
- Dockerizzazione del frontend e del backend.
- Verifica della comunicazione sulla rete Docker.
- Verifica della persistenza del database mediante bind mount.

Il database SQLite utilizzato durante i test non viene pubblicato su GitHub. L'applicazione crea un nuovo database all'avvio, se assente.

I comandi di avvio riportati sopra consentono di utilizzare una nuova istanza dimostrativa. Per conservare i dati anche dopo la rimozione del container backend è necessario configurare un montaggio persistente.
