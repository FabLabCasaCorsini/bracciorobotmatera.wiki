Questa pagina contiene informazioni essenziali per l'uso e la gestione del braccio robotico Fanny.

## Posizionamento
Il robot Fanny deve essere posizionato in posizione parallela al piano di disegno.
La distanza è data dalla lunghezza del braccio di sostegno del cavo di alimentazione che deve passare sotto al pannello e deve poter raggiungere la presa all'estremità sulla guida cavi presente sul retro del pannello. 

## Avviamento
Per avviare Fanny è sufficiente collegare la presa alla rete elettrica 220V. All'accensione si avviano le schede di controllo, Raspberry Pi e i due Arduino, e i controller degli stepper.

## Funzionamento generale
Fanny è, in estrema sintesi, un esecutore di file GCODE, similmente a cosa accade per una CNC o una stampante 3D.
La sintassi dei GCODE è quella della versione 0.9j della libreria [[GRBL]] di Arduino.

Nel seguito, tutte le directory si intendono quelle presenti nel file system della Raspberry Pi. 

Durante il funzionamento normale, Fanny esegue due serie di disegni (files GCODE)
* **Disegni fissi**: sono disegni installati stabilmente sulla Raspberry nella directory `/opt/fanny/Drawings/staged`
* **Disegni scaricati**: sono disegni realizzati tramite l'App Android di Fanny e scaricati automaticamente da un **Server Dei Disegni** dentro alla directory `/opt/fanny/Drawings/downloads`.

I disegni scaricati hanno la priorità su quelli fissi. Una volta eseguiti, i disegni scaricati vengono spostati nella directory `/opt/fanny/Drawings/archive`. Quando la directory `/opt/fanny/Drawings/downloads` è completamente vuota, Fanny riprende ad eseguire i disegni fissi.

Il controllo del robot Fanny avviene attraverso programmi Python installati sulla Raspberry Pi.
I programmi principali di controllo sono due:
* Il Downlodader: installato nella directory `/opt/fanny/Downoloader`
* Il Movemaker: installato nella directory `/opt/fanny/movemaker`



