[Wiki di GRBL (Github)](https://github.com/grbl/grbl/wiki)

[Comandi di GRBL](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands)

[Pagina di how to di GRBL](https://github.com/grbl/grbl/wiki/Using-Grbl) 

## Integrazione con Arduino IDE
E' stato necessario aggiungere un file "library.properties" per farlo accettare come libreria dalla IDE di Arduino

* Modifica al sorgente per escludere l'homing sull'asse Z

file config.h di GRBL 0.9j:

```
//#define HOMING_CYCLE_0 (1<<Z_AXIS)                // REQUIRED: First move Z to clear workspace.
#define HOMING_CYCLE_0 ((1<<X_AXIS)|(1<<Y_AXIS))  // OPTIONAL: Then move X,Y at the same time. 
```

## Configurazioni

### Inversione della la direzione degli stepper X e Y

$3=3

### Inversione direzione X e Y per l'homing

$23=3

### Offeset di pull-off dopo l'homing

$27=1

### Massimo travel 
Per X e Y:

$130=90

$131=100

### Configurazione per fine corsa NC

$5=1

## Comandi utilizzati nel software

Ridefinizione del punto 0,0 : `'G10 P0 L20 X0 Y0 Z0<new_line>'`

Coordinate assolute in mm: `'G90 G21'`

Generico movimento: `'G0Z<z>X<x>Y<y>F10'`

Soft reset: ASCII 24

Unlock: `'$X'`

Home: `'$H'`