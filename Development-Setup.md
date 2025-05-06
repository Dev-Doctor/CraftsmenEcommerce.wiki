## Setup API
Per eseguire l'API, dopo aver clonato il progetto, bisogna verificare di avere installato [Node.js](https://nodejs.org/en):
```bash
node --version
npm --version
```
Aprire un terminale nella root del progetto e eseguire il seguente comando per installare le dipendenze:
```bash
npm install
```

Al termine dell'installazione e' possibile avviare l'API usando il comando:
```bash
npm run devStart
```
## Setup Frontend
Il frontend utilizza [bootstrap 5](https://getbootstrap.com/) come framework di html e [JQuery](https://jquery.com/) come framework di Javascript.

## Setup Database
Il database che abbiamo deciso di utilizzare e' [PostGreSQL](https://www.postgresql.org/).
E' necessario installare PostGreSQL ed e' possibile trovare lo script di creazione dello schema nella cartella `/scripts/db` con identificatore `00`.