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

Uno strumento comune per flashare l'immagine live è [Unetbootin](https://unetbootin.github.io/)(for Linux, Windows and MacOS). Diverse alternative si possono trovare su https://en.wikipedia.org/wiki/List_of_tools_to_create_Live_USB_systems.

Seguire le instruzioni per lo strumento scelto.

Dopo aver creato la chiavetta USB avviabile, configurare il BIOS del PC in modo che carichi il sistema operativo dalla chiavetta USB prima di caricare quello residente sull'HDD.

Riavviando il PC dalla chiavetta USB, apparirà un menu di avvio come quello mostrato qui sotto, e deve essere scelta l'opzione “Run without persistence”. Questo avvierà la live Debian Raspberry Desktop.

Questo è lo schermo di avvio della Debian Raspberry Desktop

E questa è la live Debian Raspberry Desktop avviata.

### 2.2 Normale installazione su PC
This is the normal OS installation procedure starts in the same way as the Live Distribution option in the previous point. 
After launching the Live distribution, there is the option “Graphical Install” che installa la distribuzione Debian Raspberry Desktop permanently on the PC hard disk.
Choosing that option, starts the installation process that is a guided graphical procedure, as usual for Linux installation.
Please refer to the Debian installation process for help

2.3 Raspbian as a virtual machine
Just like as in a real PC, the Debian Raspberry Desktop can be installed inside a virtual machine. The example in this wiki is based on the Oracle VirtualBox platform, but similar operations are applicable for other virtualization platforms.
Note that a virtual environment requires sufficient RAM (at least 4GB), CPU (quad core) and HDD space (more than 40GB) to host a virtual operative system. Inoltre è consigliabile che l’HDD sia di tipo a stato solido (SSD). 

Here the key steps of the installation are given: for more information about Oracle VurtualBox, please refer to the Oracle VirtualBox documentation
rt
First, a new “Debian virtual machine” has to be created on the VirtualBox environment. This creates the disk space and the initial settings for a virtual Debian installation. Note that creating the Debian machine does NOT install the system, it only creates the disk space and the configuration settings for a subsequent Debian installation. Lo spazio disco da assegnare alla macchina virtuale deve essere di almeno 8GB.

Il prossimo passo è di collegare alla macchina virtuale il file ISO come scaricato al punto 1 in modo che sia visto come un DVD virtuale. Questa opzione è disponibile tra le opzioni di configurazione della nuova macchina Debian virtuale appena creata

A questo punto è possibile avviare la macchina virtuale. Siccome l’immagine ISO scaricata è l’immagine di un disco avviabile, VirtualBox avvierà il file ISO proprio come se un vero DVD fosse stato inserito nella macchina virtuale.

Da questo punto in poi l’installazione procede come per l’installazione su di un PC fisico, come descritto al punto 2.2
Al termine una Debian Raspberry Desktop sarà installata in un ambiente virtuale insieme al sistema ospitante.


