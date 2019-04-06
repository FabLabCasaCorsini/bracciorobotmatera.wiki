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
$ sudo raspi-config
* selezionare la voce "2 Network Options"
* Selezionare la voce "N2 Wi-fi" 
* La mascherà richiederà l'SSID e la passkey per accedere alla WiFi.
* Configurare la WiFi disponibile. 

Questa configurazione andrà modificata ogni volta che si cambia rete wireless.
E' possibile modificarla senza collegare monitor, mouse e tastiera connettendosi alla Raspberry Pi con un cavo ethernet.


