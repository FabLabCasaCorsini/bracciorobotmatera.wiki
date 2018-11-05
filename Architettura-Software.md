Questa figura dà una rappresentazione schematica dell'architettura del sistema Braccio Robotico Matera.
_Si tratta di una versione provvisoria, ancora da rivedere e confermare._

![Architettura software](https://github.com/FabLabCasaCorsini/bracciorobotmatera/blob/master/docs/images/RPi-SW-Arch01.dia)

I blocchi celesti sono quelli da sviluppare.

I blocchi verdi sono quelli già disponibili.

## Descrizione generale dell'architettura

Il sistema riceve i disegni da rappresentare sotto forma di file testuali contenenti istruzioni in GCode compatibile con i codici di GRBL.

I file possono arrivare da due fonti:
* Generati dall'App Android 
* Disegni caricati manualmente dopo conversione in GCode (disegni forniti offline)

l'App Android permette di disegnare direttamente sullo schermo e di trasferire i disegni al sistema. Viene utilizzato Google Drive come mezzo di trasferimento file, attraverso le sue API in modalità REST.

I disegni offline invece sono caricati manualmente attraverso secure shell (SCP).

Sulla Raspberry Pi 


