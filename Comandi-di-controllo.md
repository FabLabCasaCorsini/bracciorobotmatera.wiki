In questa pagina sono descritti i comandi principali da utilizzare da una console Linux per gestre i processi di controllo attraverso il Supervisor.

Per connettersi alla console della Raspberry è necessario avviare una sessione SSH. Sotto Windows si può utilizzare lo strumento **Putty**.

Sotto Linux si accede con:

`$ ssh pi@<indirizzoIP_raspberry>`

Per sapere se il supervisor è attivo, si può utilizzare il comando:

`$ sudo service supervisor status`

o più semplicemente

`$ superstatus`

Si ottiene una risposta simile alla seguente

```
● supervisor.service - LSB: Start/stop supervisor``
   Loaded: loaded (/etc/init.d/supervisor; generated; vendor preset: enabled)``
   Active: active (running) since Sun 2019-04-28 00:13:59 CEST; 17h ago``
     Docs: man:systemd-sysv-generator(8)``
   CGroup: /system.slice/supervisor.service``
           ├─ 529 /usr/bin/python /usr/local/bin/supervisord -c /etc/supervisord.conf``
           └─3274 python /opt/fanny/movemaker/movemaker.py``

apr 28 00:13:54 fanny systemd[1]: Starting LSB: Start/stop supervisor...``
apr 28 00:13:59 fanny supervisor[376]: Starting supervisor:  ERROR.``
apr 28 00:13:59 fanny systemd[1]: Started LSB: Start/stop supervisor.``
```
(Nota: il messaggio "_fanny supervisor[376]: Starting supervisor:  ERROR._" può essere ignorato)

Il Supervisor dovrebbe essere avviato automaticamente all'avvio della Raspberry. Se ciò non fosse, si può tentare il riavvio con il comando:

`$ sudo service supervisor start`

Con il Supervisor avviato, è possibile accedere all'interfaccia di controllo di Fanny con il comando '**fannyctl**'

```
$ fannyctl
downloader                       RUNNING   pid 3270, uptime 2:12:29
movemaker                        RUNNING   pid 3274, uptime 2:11:24
fanny>
```
Il comando risponde con lo stato dei processi del downloader e del movemaker e attende un comando con il prompt "fanny>"

Per fermare un processo: `fanny> stop <nome_processo>`

Per avviare un processo: `fanny> start <nome_processo>`

Per conoscere lo stato dei processi: `fanny> status`

I comandi possono essere inviati anche direttamente dalla console Linux, senza entrare nel programma di controllo:

Per fermare un processo: `$ fannyctl stop <nome_processo>`

Per avviare un processo: `$ fannyctl start <nome_processo>`

Per conoscere lo stato dei processi: `$ fannyctl status`

I log file dei processi di Fanny sono 

`/opt/fanny/Downloader/downloader.log` e `/opt/fanny/Downloader/downloader.log`

Si può accedere direttamente alla stampa a video delle ultime linee dei log con:

`$ wlogd`   per il Downloader

`$ wlogm`   per il MoveMaker

Per arrestare correttamente tutti i processi ed il Supervisor insieme, si può dare il comando

`$ fannyctl shutdown`

