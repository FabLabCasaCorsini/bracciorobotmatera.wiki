Lo Scheduler del sistema del Braccio Robotico è realizzato dalla [libreria Python Supervisor](http://supervisord.org/)

Questa che segue è la procedura di installazione e configurazione del Supervisor sulla Raspberry Pi per il progetto del Braccio Robotico Matera.

# Installazione
Per l'installazione, la Raspberry Pi deve avere accesso internet. Una volta collegata ad internet, Supervisor può essere installato mediante il package manager **pip**:

`$ sudo pip install supervisor`

Supervisor può anche essere installato come pacchetto Debian, ma è preferibile installarlo come pacchetto Python perché l'utility pip installerà la versione più aggiornata.

L'installazione di Supervisor installa i seguenti comandi: 
* **supervisord**: il programma che realizza la supervisione dei processi
* **supervisorctl**: l'utility a riga di comando per controllare e gestire le attività di supervisord

# Configurazione
Supervisor è uno strumento completo di gestione dei processi e delle attività. Per cui, l'integrazione dei componenti del progetto del Braccio Robotico Matera si traduce nell'opportuna configurazione di Supervisor sulla Raspberry.

**Nota**: In tutto quello che segue, si assume che tutti i componenti di controllo del Braccio Robotico saranno installati sotto la directory **/opt/fanny**. Se verrà scelta una directory diversa, la configurazione dovrà essere allineata corrispondentemente.

La configurazione di Supervisor è contenuta in un file chiamato **supervisord.conf**. 
