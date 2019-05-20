Questa pagina contiene informazioni essenziali per l'uso e la gestione del braccio robotico Fanny.

## Posizionamento
Il robot Fanny deve essere posizionato in posizione parallela al piano di disegno.
La distanza è data dalla lunghezza del braccio di sostegno del cavo di alimentazione che deve passare sotto al pannello e deve poter raggiungere la presa all'estremità sulla guida cavi presente sul retro del pannello. 

## Avviamento
Per avviare Fanny è sufficiente collegare la presa alla rete elettrica 220V. All'accensione si avviano le schede di controllo, Raspberry Pi e i due Arduino, e i controller degli stepper.

## Funzionamento generale
Fanny è, in estrema sintesi, un esecutore di file GCODE, similmente a cosa accade per una CNC o una stampante 3D.
La sintassi dei GCODE è quella della libreria [[GRBL]] di Arduino.

Durante il funzionamento normale, Fanny esegue due serie di disegni:
* Disegni installati: 

Il controllo del robot Fanny avviene attraverso programmi Python installati sulla Raspberry Pi.
I programmi principali di controllo sono due:
* Il Downlodader: installato nella directory `/opt/fanny/Downoloader`
* Il Movemaker: installato nella directory `/opt/fanny/movemaker`



