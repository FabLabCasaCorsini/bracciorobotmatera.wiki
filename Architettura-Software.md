Questa figura dà una rappresentazione schematica dell'architettura del sistema Braccio Robotico Matera.
_Si tratta di una versione provvisoria, ancora da rivedere e confermare._

![Architettura software](https://github.com/FabLabCasaCorsini/bracciorobotmatera/blob/master/docs/images/RPi-SW-Arch01.png)

I blocchi celesti sono quelli da sviluppare. I blocchi verdi sono quelli già disponibili.

## Descrizione generale dell'architettura

Il sistema riceve i disegni da rappresentare sotto forma di file testuali contenenti istruzioni in GCode compatibile con i codici di [[GRBL]]

I file possono arrivare da due fonti:
* Generati dall'**App Android** 
* Disegni caricati manualmente dopo conversione in GCode (disegni forniti offline)

L'**App Android** permette di disegnare direttamente sullo schermo e di trasferire i disegni al sistema. Viene utilizzato Google Drive come mezzo di trasferimento file, attraverso [le sue API](https://developers.google.com/drive/api/v3/reference/) in modalità [REST](https://it.wikipedia.org/wiki/Representational_State_Transfer).

I disegni offline invece sono caricati manualmente attraverso secure shell (SCP).

Sulla Raspberry Pi sono presenti 3 processi (daemon) principali: 
- Il **Downloader**: Monitora la cartella condivisa su drive e scarica i nuovi disegni caricati dall'App utilizzando un'interfaccia [REST](https://it.wikipedia.org/wiki/Representational_State_Transfer)
- il **GRBL Feeder**: Monitora due cartelle nella Raspberry e invia, con un ordine opportuno, il GCode verso l'Arduino che controlla la penna luminosa
- il **Controllo Ruote**: Sposta il veicolo al termine di un disegno e per iniziare il successivo.
- Lo **Scheduler**: E' il processo che invia comandi agli altri componenti in modo da coordinare il tutto. E' anche il primo processo da avviare all'inizio e che si occupa di avviare gli altri, e di riavviarli in caso di problemi (crash)

Le due schede Arduino si hanno due ruoli distinti:

- **Arduino #1 "Picasso"** si occupa di controllare il disegno sulla superficie fluorescente utilizzando [[GRBL]]

- **Arduino #2 "Taxi"** si occupa di controllare la posizione del robot attraverso il movimento delle ruote.
