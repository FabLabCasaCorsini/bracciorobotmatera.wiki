Lo Scheduler del sistema del Braccio Robotico è realizzato dalla [libreria Python Supervisor](http://supervisord.org/)

Supervisor è uno strumento di gestione di processi ed attività come demoni (daemon) Linux che permette l'avvio, l'arresto, il monitoraggio dello stato e la schedulazione. Supervisor può essere controllato sia **da riga di comando** sulla console Linux, sia attraverso una **interfaccia HTTP/XML-RPC**. L'interfaccia HTTP/XML-RPC permette il controllo remoto dei processi.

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

La configurazione di Supervisor è contenuta in un file chiamato **supervisord.conf**.  Dovendo Supervisor partire come servizio di Linux e quindi in maniera non interattiva, è necessario posizionare questo file in una locazione standard.
Per questa configurazione viene utilizzata la directory **/etc**. Per creare la prima versione standard del file supervisord.conf, eseguire il comando seguente in una directory su cui si hanno diritti di scrittura:

```
$ echo_supervisord_conf > supervisord.conf
$ sudo mv supervisord.conf /etc
```

In questa sezione verranno descritte le sole configurazioni rilevanti per il Braccio Robotico Matera.

## Configurazione dell'interfaccia HTTP/XML-RPC

Per questo progetto viene utilizzata la modalità accessibile da internet.
E' necessario configurare le seguenti sezioni:

```
;[unix_http_server]
;file=/tmp/supervisor.sock   ; the path to the socket file
;chmod=0700                 ; socket file mode (default 0700)
;chown=nobody:nogroup       ; socket file uid:gid owner
;username=user              ; default is no username (open server)
;password=123               ; default is no password (open server)

[inet_http_server]         ; inet (TCP) server disabled by default
port=*:9090                 ; ip_address:port specifier, *:port for all iface
username=fannyadm           ; default is no username (open server)
password=<specifica passw>  ; default is no password (open server)
```
**Note**:
* Commentare TUTTA la sezione [unix_http_server] con ';'
* Definire una buona password per la sezione [inet_https_server] nel caso si preveda di esporre supervisord all'internet pubblica.

## Configurazione di supervisorctl

```
[supervisorctl]
;serverurl=unix:///tmp/supervisor.sock ; use a unix:// URL  for a unix socket
serverurl=http://localhost:9090 ; use an http:// url to specify an inet socket
username=fannyadm              ; should be same as in [*_http_server] if set
password=<specifica passw>     ; should be same as in [*_http_server] if set
prompt=fanny         ; cmd line prompt (default "supervisor")
history_file=~/.sc_history  ; use readline history if available
```

**Note**:
* Commentare la prima riga "serverurl=unix:///tmp/supervisor.sock" con un ';'
* username e password sono le stesse definite nella sezione [inet_https_server].

L'utente "pi" può invocare supervisorctl con l'alias **fannyctl**.

A questo punto la configurazione MINIMA di supervisor è pronta.
 
Eseguendo fannyctl si dovrebbe avere il prompt 'fanny> ' ed eseguire i comando 'help':

```
$ fannyctl
fanny> help

default commands (type help <topic>):
=====================================
add    exit      open  reload  restart   start   tail   
avail  fg        pid   remove  shutdown  status  update 
clear  maintail  quit  reread  signal    stop    version

fanny>
```

## Avvio automatico di Supervisor all'avvio della Raspberry

E' necessario che Supervisor si avvii automaticamente all'avvio della Raspberry. Per far ciò è possibile configurare supervisord come servizio SystemD di Linux.

La configurazione avviene aggiungendo il file **supervisor.service** nella directory `/etc/systemd/system`.

Il [file di avvio del servizio SystemD](https://github.com/FabLabCasaCorsini/bracciorobotmatera/blob/master/source/raspberry/supervisor/supervisor.service) è nel repository.

Successivamente ricaricare i servizi di SystemD con:

$ sudo systemctl daemon-reload

L'utente "pi" può verificare lo stato del servizio supervisor con l'alias **superstatus**:

```
$ superstatus
● supervisor.service - LSB: Start/stop supervisor
   Loaded: loaded (/etc/init.d/supervisor; generated; vendor preset: enabled)
   Active: active (running) since Sun 2019-04-28 00:13:59 CEST; 12h ago
     Docs: man:systemd-sysv-generator(8)
   CGroup: /system.slice/supervisor.service
           ├─529 /usr/bin/python /usr/local/bin/supervisord -c /etc/supervisord.conf
           ├─562 python /opt/fanny/Downloader/downloader.py
           └─563 python /opt/fanny/movemaker/movemaker.py

apr 28 00:13:54 fanny systemd[1]: Starting LSB: Start/stop supervisor...
apr 28 00:13:59 fanny supervisor[376]: Starting supervisor:  ERROR.
apr 28 00:13:59 fanny systemd[1]: Started LSB: Start/stop supervisor.
```

## Configurazione dei processi del Braccio Robotico Matera

Ciascun eseguibile controllato da Supervisor è un **Program** e avrà una sua sezione all'interno della file di configurazione supervisord.conf.

Viene descritta nel seguito la configurazione minimale per il **Downloader**.

```
[program:downloader]
command=/opt/fanny/Downloader/downloader.py              
autostart=true 
```

Con questa configurazione, il Downloader parte automaticamente all'avvio di Supervisord e può essere controllato da Supervisorctl come ad esempio:

```
$ supervisorctl 
downloader                       RUNNING   pid 19908, uptime 0:03:08
fanny> status
downloader                       RUNNING   pid 19908, uptime 0:03:14
fanny> stop downloader
downloader: stopped
fanny> 
```
