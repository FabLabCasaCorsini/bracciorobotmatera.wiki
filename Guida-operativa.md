Questa pagina contiene informazioni essenziali per l'uso e la gestione del braccio robotico Fanny.

## Posizionamento
Il robot Fanny deve essere posizionato in posizione parallela al piano di disegno.
La distanza è data dalla lunghezza del braccio di sostegno del cavo di alimentazione che deve passare sotto al pannello e deve poter raggiungere la presa all'estremità sulla guida cavi presente sul retro del pannello. 

## Avviamento
Per avviare Fanny è sufficiente collegare la presa alla rete elettrica 220V. All'accensione si avviano le schede di controllo, Raspberry Pi e i due Arduino, e i controller degli stepper.

Dall'accensione, il primo disegno viene eseguito dopo un'attesa di 10 secondi.

**Nota**: Alla prima accensione, Fanny si muoverà **da sinistra a destra** per effettuare il primo disegno. Dopo il primo disegno, Fanny memorizza la posizione dell'ultimo disegno in modo da spostarsi nella giusta direzione, anche dopo lo spegnimento e la riaccensione.  
Se però non si ha la sicurezza della direzione del moto di Fanny all'accensione, si consiglia di posizionarla in una zona centrale rispetto al pannello.

**Nota per lo spegnimento**: Fanny può essere spenta semplicemente togliendo l'alimentazione. Per alcune limitazioni nella versione attuale del programma, **si raccomanda di spegnere il robot mentre sta eseguendo un disegno** o comunque **quando è FERMO**. Evitare, per quanto possibile, di spegnerlo mentre si sposta da una posizione del pannello all'altra. Il motivo è per allineare la posizione salvata in memoria con la posizione fisica ed evitare che cerchi di andare oltre il pannello (non abbiamo purtroppo integrato ancora un fine-corsa)

## Funzionamento generale
Fanny è, in estrema sintesi, un esecutore di file GCODE, con un funzionamento simile a quello di una CNC o una stampante 3D. La sintassi dei GCODE è quella della **versione 0.9j della libreria [[GRBL]]** di Arduino.

Fanny esegue i disegni dei GCODE su tre posizioni del pannello fotosensibile. La posizione "A" è quella più a destra, seguono poi "B" e "C". Dopo aver disegnato in posizione "A", si muove in zona centrale sulla "B" e poi a destra sulla "C", per poi tornare indietro nuovamente in "A".

Nel seguito, tutte le directory si intendono quelle presenti nel file system della Raspberry Pi. 

Durante il funzionamento normale, Fanny esegue due serie di disegni (files GCODE)
* **Disegni fissi**: sono disegni installati stabilmente sulla Raspberry nella directory `/opt/fanny/Drawings/staged`
* **Disegni scaricati**: sono disegni realizzati tramite l'App Android di Fanny e scaricati automaticamente da un **Server Dei Disegni** dentro alla directory `/opt/fanny/Drawings/downloads`.

I disegni scaricati hanno la priorità su quelli fissi. Una volta eseguito, ciascun disegno scaricato viene spostato nella directory `/opt/fanny/Drawings/archive`. Quando la directory `/opt/fanny/Drawings/downloads` è completamente vuota, Fanny riprende ad eseguire i disegni fissi.

Il controllo del robot Fanny avviene attraverso programmi Python installati sulla Raspberry Pi.
I programmi principali di controllo sono due:
* Il Downlodader: installato nella directory `/opt/fanny/Downloader`
* Il Movemaker: installato nella directory `/opt/fanny/movemaker`

Il Downloader si occupa di scaricare i disegni dal Server dei Disegni nella directory dei downloads. Il Movemaker si occupa di trasferire il contenuto di ciascun file GCODE all'Arduino di controllo del braccio e della torcia led UV e di muovere le ruote di Fanny tra un disegno e l'altro.

## Accesso a Linux della Raspberry di Fanny

Per accedere all'ambiente Linux Raspbian della Raspberry di Fanny occorre scoprire l'indirizzo IP di della sua interfaccia wireless ed utilizzare un **client SSH**.

Nel wiki si può trovare un [modo per scoprire l'indirizzo IP di Fanny](https://github.com/FabLabCasaCorsini/bracciorobotmatera/wiki/Configurazione-della-Raspberry#come-trovare-lindirizzo-ip-della-raspberry).

L'username per accedere è "pi". La password è stata modificata rispetto al default. Per avere la password contattare il Team di Casa Corsini.

Dopo l'accesso alla Raspberry, è possibile utilizzare i comandi descritti nella pagina wiki dei [[Comandi di controllo]]


