[Wiki di GRBL (Github)](https://github.com/grbl/grbl/wiki)

## Integrazione con Arduino IDE
E' stato necessario aggiungere un file "library.properties" per farlo accettare come libreria dalla IDE di Arduino

[Pagina di how to di GRBL](https://github.com/grbl/grbl/wiki/Using-Grbl) 

## Orientazione del moto 

* Settaggi di GRBL per la direzione del moto

$3=3

## Orientazione dell'Auto Home

Sono state effettuate le seguenti modifiche:

* Modificato il file config.h di GRBL 0.9j:
```
//#define HOMING_CYCLE_0 (1<<Z_AXIS)                // REQUIRED: First move Z to clear workspace.
#define HOMING_CYCLE_0 ((1<<X_AXIS)|(1<<Y_AXIS))  // OPTIONAL: Then move X,Y at the same time. 
```
* Settaggio di GRBL per l'homing

$23=3

## Massimo travel 
Per X e Y:

$130=90

$131=100

## Configurazione fine corsa NC

$5=1