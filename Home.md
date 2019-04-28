# BraccioRobotMatera Wiki!

## Architettura Generale
Questa è l'architettura generale del sistema disegnata nell'Open Fablab del 5 settembre 2018:

<img src="https://github.com/FabLabCasaCorsini/bracciorobotmatera/blob/master/docs/images/Arch_dis_0509.jpg" width=500>

## Sezione Hardware

[[Scheda controllo Stepper con Arduino]]

## Sezione Software

[[Architettura Software]]

[[Piano Software]]

### Ambiente di programmazione per Raspberry
Per programmare e configurare i componenti software per la scheda Raspberry senza avere fisicamente la Raspberry a disposizione, è possibile creare un ambiente di programmazione sul proprio PC .
Per far ciò può utilizzare la [[Debian Raspberry Desktop]]

### Configurazione della Raspberry
Per l'applicazione del Braccio Robotico è necessario configurare opportunamente la Raspberry per attivare i servizi necessari al controllo remoto

[[Configurazione della Raspberry]]

### Componenti Software
Componenti sviluppati per la scheda Raspberry:
* Supervisor  ( [repo di configurazione](https://github.com/FabLabCasaCorsini/bracciorobotmatera/tree/master/source/raspberry/supervisor) )
  * Procedura di [[installazione del Supervisor]]
* Downloader  ( [Codice nel repo](https://github.com/FabLabCasaCorsini/bracciorobotmatera/tree/master/source/raspberry/Downloader) )
* MoveMaker  ( [Codice nel repo](https://github.com/FabLabCasaCorsini/bracciorobotmatera/tree/master/source/raspberry/movemaker) )

### Strumenti Software
[[GRBL]]

Per testare GRBL con gli stepper abbiamo utilizzato Universal GCode Sender (UGS)
[Github repo di UGS](https://github.com/winder/Universal-G-Code-Sender)
