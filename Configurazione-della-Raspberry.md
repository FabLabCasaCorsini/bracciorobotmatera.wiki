Queste sono le configurazioni specifiche della Raspberry Pi necessarie per il controllo remoto del Braccio Robotico.

## Attivazione di SSH

Questa è l'operazione preliminare a tutte le altre, che può essere effettuata utilizzando monitor connesso con cavo HDMI, tastiera e mouse USB.

* Aprire una console di comando
* Lanciare l'utility raspi-config

`$ sudo raspi-config`

* selezionare la voce "5 Interfacing Options"
* Selezionare la voce "P2 SSH" e selezionare l'opzione "Enable"

## Configurazione della WiFi

* Aprire una console di comando
* Lanciare l'utility raspi-config

`$ sudo raspi-config`

* selezionare la voce "2 Network Options"
* Selezionare la voce "N2 Wi-fi" 
* La maschera richiederà l'SSID e la passkey per accedere alla WiFi.

## IP Statico per l'interfaccia Ethernet

La configurazione del WiFi feve essere modificata ogni volta che si cambia rete wireless.
Per modificarla senza collegare monitor, mouse e tastiera, è necessario avere la possibilità di connettendosi alla Raspberry Pi con un cavo ethernet. 

Per questo motivo si configura l'indirizzo **192.168.0.10** all'interfaccia di rete ethernet come segue.

* Editare il file /etc/dhcpcd.conf con:

`$ sudo nano /etc/dhcpcd.conf`

* Scommentare la sezione dell'IP statico e modificarla come segue:

```
interface eth0

static ip_address=192.168.0.10/24

static ip6_address=fd51:42f8:caae:d92e::ff/64

static routers=192.168.0.2

static domain_name_servers=192.168.0.2 8.8.8.8

nogateway
```

Così facendo, sarà possibile eventualmente connettere la Raspberry con un cavo Ethernet ad un PC avente indirizzo IP statico **192.168.0.2**

**A questo punto è necessario riavviare la Raspberry Pi**

## Come trovare l'indirizzo IP della Raspberry

La prossima connessione potrà avvenire tramite WiFi o tramite la connessione Ethernet configurate. Se viene usata la WiFi sarà necessario trovare l'indirizzo IP assegnato dal router wireless.
Se non si ha accesso di amministratore al router wireless, l'indirizzo della Raspberry può essere ricercato da un'altro PC utilizzando un software di network scanning o, da Linux, con i conmadi:

```
$ ifconfig

...

$ arp -a

...

fanny (192.168.1.34) at b8:27:eb:aa:eb:32 [ether] on eno1
```

Se il comando arp -a non dovesse elencare la Raspberry, si può utilizzare il comando

```

$ nmap -sP 192.168.1.1/24

Starting Nmap 7.01 ( https://nmap.org ) at 2019-04-06 13:17 CEST
Nmap scan report for 192.168.1.1
Host is up (0.050s latency).
Nmap scan report for TL-WA850RE (192.168.1.2)
Host is up (0.0021s latency).
Nmap scan report for alberto-dell (192.168.1.4)
Host is up (0.00020s latency).
Nmap scan report for fanny (192.168.1.34)
Host is up (0.0078s latency).
Nmap scan report for alberto-dell (192.168.1.35)
Host is up (0.00036s latency).
Nmap scan report for android-e092a7d6924d9afc (192.168.1.102)
Host is up (0.095s latency).
Nmap done: 256 IP addresses (6 hosts up) scanned in 15.71 seconds

```

L'indirizzo 192.168.1.1 è quello della sottorete della WiFi.

## Cambiare l'hostname della Raspberry

Per meglio riconoscere la scheda, si può assegnare un hostname specifico, ad esempio 'Fanny'.

* Aprire una console di comando
* Lanciare l'utility raspi-config

`$ sudo raspi-config`

* selezionare la voce "2 Network Options"
* Selezionare la voce "N1 Hostname" 
* La maschera richiederà di inserire il nuovo hostname da assegnare.

## Cambiare la password di Pi

In previsione di utilizzare Fanny in maniera remota via Internet, è raccomandabile cambiare la password dell'account 'pi'.

* Aprire una console di comando
* Lanciare l'utility raspi-config

`$ sudo raspi-config`

* Selezionare la voce "1 Change User Password"
* Apparirà il prompt di Raspbian chiedendo di immettere la nuova password

**Annotare la nuova password in un posto sicuro**. In caso di smarrimento della password sarà necessario utilizzare monitor, tastiera e mouse per poter riaccedere alla Raspberry

## Configurare Python 3 come interprete Python

Inizialmente la versione di default di Python è la versione 2.7.x
Per avere Python 3.x come interprete di default eseguire i comandi:

```
$ sudo update-alternatives --install /usr/bin/python python /usr/bin/python3 10`
update-alternatives: viene usato /usr/bin/python3 per fornire /usr/bin/python (python) in modalità automatica`
```

Se vengono aggiunte altre versioni di Python, è possibile scegliere la vesrione da usare con il comando:

`$ sudo update-alternatives --config python`




