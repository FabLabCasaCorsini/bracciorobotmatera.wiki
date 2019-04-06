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
* La mascherà richiederà l'SSID e la passkey per accedere alla WiFi.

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
```

Così facendo, sarà possibile eventualmente connettere la Raspberry con un cavo Ethernet ad un PC avente indirizzo IP statico **192.168.0.2**



