# Installare Debian per Raspberry senza scheda RPi.

Avere sul proprio PC un ambiente di sviluppo compatibile con Raspbian permette lo sviluppo di oggetti software che possono essere facilmente installati ed utilizzati sulla scheda RPi, togliendo la necessità di avere molte schede RPi quando lo sviluppo viene effettuato da un team di diversi sviluppatori.

Componenti sviluppati su piattaforme indipendenti dall'architettura della CPU, come **Java**, **Javascript**, **Python** e tutti i linguaggi di script, interpretati e basati su bytecode, saranno immediatamente utilizzabili sulla RPi. Linguaggi compilati come C and C++ richiedono l'utilizzo di un cross-compilatore per generare eseguibili compatibili con la CPU della RPi (processore ARMv8).

Questa è una breve nota su come installare un ambiente Debian Raspberry Desktop su di un PC.

## 1. Download
Dal sito https://www.raspberrypi.org/downloads/ si può scaricare il file ISO, che ha un nome del tipo **2018-06-27-rpd-x86-stretch.iso**.

## 2. Installazione

A questo punto si hanno 3 opzioni: 
* Flashare l'immagine su una chiavetta USB ed usarla come **distribuzione live**
* Installarla **su un PC** come un normale sistema operativo Debian
* Installarla come **macchina virtuale**

### 2.1 Distribuzione Live
Per mezzo di un installatore di immagini live, flashare l'immagine ISO scaricata come al punto 1. su una chiavetta USB pulita con almeno 4 GB di spazio.

Uno strumento comune per flashare l'immagine live è [Unetbootin](https://unetbootin.github.io/) (for Linux, Windows and MacOS). Diverse alternative si possono trovare su https://en.wikipedia.org/wiki/List_of_tools_to_create_Live_USB_systems.

Seguire le instruzioni per lo strumento scelto.

Dopo aver creato la chiavetta USB avviabile, configurare il BIOS del PC in modo che carichi il sistema operativo dalla chiavetta USB prima di caricare quello residente sull'HDD.

Riavviando il PC dalla chiavetta USB, apparirà un menu di avvio come quello mostrato qui sotto, e deve essere scelta l'opzione “**Run without persistence**” che avvierà la live Debian Raspberry Desktop:

<img src="https://github.com/FabLabCasaCorsini/bracciorobotmatera/blob/master/docs/images/RBDLiveStart.jpg" width=600>

Questo è lo splash di avvio della Debian Raspberry Desktop live:
<img src="https://github.com/FabLabCasaCorsini/bracciorobotmatera/blob/master/docs/images/RBDStarupScreen.jpg" width=600>

E questa è la live Debian Raspberry Desktop live avviata.
<img src="https://github.com/FabLabCasaCorsini/bracciorobotmatera/blob/master/docs/images/RBDDesktop.jpg" width=600>

### 2.2 Normale installazione su PC
Questa è una opzione poco usata perché, normalmente, non si dedica un intero PC o laptop solo all'utilizzo per lo sviluppo per Raspberry. Tuttavia è sempre possibile Installare Debian Raspberry Desktop su PC, essendo questa una distribuzione Linux come altre. 

L'installazione di Debian Raspberry Desktop su PC richiede gli stessi passi iniziali come per la creazione della installazione live, fino alla creazione della chiavetta USB avviabile.

Riavviando il PC dalla chiavetta USB, apparirà un menu di avvio come quello mostrato in precedenza, e deve essere scelta l'opzione “**Graphical Install**”. Scegliendo questa opzione, viene avviato il processo di installazione grafico come per qualsiasi altra distribuzione Linux.
Fare riferimento alla [documentazione di Debian](https://www.debian.org/CD/) per istruzioni più dettagliate.

### 2.3 Raspberry Desktop come macchina virtuale
Proprio come su di un PC reale, la Debian Raspberry Desktop può essere installata su di una [macchina virtuale](https://it.wikipedia.org/wiki/Macchina_virtuale). 
L'esempio in questa wiki è basato sulla piattaforma [Oracle VirtualBox](https://www.virtualbox.org/), ma operazioni simili sono applicabili anche per altre piattaforme di virtualizzazione.

Notare che un ambiente virtuale richiede RAM a sufficienza (**almeno 4GB**), buona CPU (**Quad Core**) e spazio su disco (**più di 40GB**) per ospitare un sistema operativo virtuale. Inoltre è consigliabile che l’HDD sia di tipo a stato solido (**SSD**). 

Qui vengono descritti i passi chiave per l'installazione virtuale: per maggiori dettagli su Oracle VurtualBox, fare riferimento alla sua [documentazione](https://www.virtualbox.org/wiki/Documentation). 

Per prima cosa, una nuova “**Debian virtual machine**” deve essere creata nell'ambiente VirtualBox. 
Notare che creare la macchina virtuale Debian non installa il sistema: questo crea solo lo spazio disco e i settaggi iniziali necessari per la successiva installazione di una Debian virtuale. 
Lo spazio disco da assegnare alla macchina virtuale deve essere di almeno 8GB.

Il passo successivo è quello di **collegare alla macchina virtuale il file ISO** scaricato al Punto 1, in modo che sia visto come un DVD virtuale. 
Questa opzione è disponibile tra le opzioni di configurazione della nuova macchina Debian virtuale appena creata
<img src="https://github.com/FabLabCasaCorsini/bracciorobotmatera/blob/master/docs/images/DebianVM01.png" width=600>

A questo punto è possibile avviare la macchina virtuale. Essendo la ISO l’immagine di un DVD avviabile, VirtualBox avvierà il file ISO proprio come se un vero DVD fosse stato inserito nella macchina virtuale.

Da questo punto in poi l’installazione procede come per l’installazione su di un PC fisico: nella finestra della macchina virtuale apparirà il menu di boot da cui si selezionerà "Graphical Install", come descritto al punto 2.2.
<img src="https://github.com/FabLabCasaCorsini/bracciorobotmatera/blob/master/docs/images/DebianVM02.png" width=600>

La procedura di installazione del sistema è identica a quella dell'installazione su di un PC reale
<img src="https://github.com/FabLabCasaCorsini/bracciorobotmatera/blob/master/docs/images/DebianVM03.png" width=600>

Al termine il sistema Debian Raspberry Desktop sarà installato in un ambiente virtuale insieme al sistema ospitante.
<img src="https://github.com/FabLabCasaCorsini/bracciorobotmatera/blob/master/docs/images/DebianVM04.png" width=600>

A questo punto la Raspberry Desktop virtuale è pronta per l'utilizzo.