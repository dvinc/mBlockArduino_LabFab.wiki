# Utilisation du mBot ranger

## Caractéristiques du robot

![mBot Ranger](http://learn.makeblock.com/en/wp-content/themes/makeblock/images/robot/Land_Raider5-450x300.jpg)

- Main Control Board : Arduino Mega 2560, 256KB flash memory, 8KG SRAM, 4KB EEPROM
- Sensor : 
    - 2 x Light sensor
    - 1 x Sound sensor
    - 1 x Gyroscope
    - 1 x Temperature sensor
    - 1 x Ultrasonic sensor
    - 1 x Line follower
- Speaker : 1 x Buzzer
- Battery : 6 x AA battery
- Motor : 2 x 400 RPM Encoder Motor

## Bibliothèque Arduino

La carte embarqué est la Auriga, on commence donc par

    #include "MeAuriga.h"

## Moteurs / encodeurs		
La gestion des moteurs est différente avec le mBot Ranger. Celui ci est équipé de moteurs avec encodeurs. Les encodeurs permettent de mesurer la rotation des des roues. Ils permettent aussi l’asservissement des roues en vitesse ou en position.
L’asservissement permet de s’assurer de rotation définie des roues, malgré les différentes perturbations : niveau de batterie, pente, frottements…

### utilisation directe des moteurs (commande en tension) :
Il est possible de commander directement la valeur de PWM envoyée aux moteurs, comme avec les robots mBot. 

On declare le moteur: 

    MeEncoderOnBoard Encoder_1(SLOT1);

La commande pour définir la valeur de PWM du moteur est:

    Encoder_1.setMotorPwm(valeur);

### utilisation des moteurs avec asservissement

L’asservissement permet de commander le moteur pour une vitesse de rotation précise (asservissement en vitesse), ou pour effectuer un nombre de tours précis (asservissement en position). La mise en place est un peu pus complexe.

L’asservissement utilise :

- le décompte des impulsions fournies par les roes codeuses pour mesurer la rotation des roues,

- un régulateur PID (proportionnel, intégral, dérivée) pour le contrôle de la tension envoyée au moteur.

### Mise en place		

Il faut donc s’assurer que ces deux fonctions sont toujours actives dans le programme Arduino que l’on écrit.
Pour gérer le décompte des impulsions, on utilise les interruptions (petites fonctions déclenchées sur un événement tel que le changement d’état d’une entrée). On écrit donc un « gestionnaire d’interruption » pour chacun des encodeurs, et on le connecte à l’interruption correspondante dans le setup().

Le régulateur PID compare régulièrement la vitesse / position réelle de la roue et la valeur demandée (consigne). Il en déduit alors la valeur de PWM à appliquer au moteur. Ce calcul doit se faire très régulièrement, et est déclenché par la fonction `encoder.loop()`. Il est logique de l’appeler dans la fonction `loop()`, cependant, si la boucle utilise des délais, l’asservissement ne sera pas mis à jour pendant le temps d’attente. Ceci peut poser des problèmes d’asservissement erratique lors de délais (le moteur reste bloqué à le même vitesse le temps du délai).

Pour que l’asservissement continue à s’effectuer, on réimplémente une fonction `_delay()`, qui appelle la fonction `_loop()` tout le temps de l’attente. `_loop()` est également appelée depuis la boucle principale (`loop()`). On placera dans `_loop()` toutes les fonctions devant être appelée continuellement, donc ici `encoder.loop()`.

### Utilisation

```Arduino
#include <MeAuriga.h>

//Encoder Motor
MeEncoderOnBoard Encoder_1(SLOT1);
MeEncoderOnBoard Encoder_2(SLOT2);

// Routine d'interruption encodeur moteur 1
void isr_process_encoder1(void)
{
   if(digitalRead(Encoder_1.getPortB()) == 0){
      Encoder_1.pulsePosMinus();
   }else{
      Encoder_1.pulsePosPlus();
   }
}

// Routine d'interruption encodeur moteur 2
void isr_process_encoder2(void)
{
   if(digitalRead(Encoder_2.getPortB()) == 0){
      Encoder_2.pulsePosMinus();
   }else{
      Encoder_2.pulsePosPlus();
   }
}

double angle_rad = PI/180.0;
double angle_deg = 180.0/PI;

void setup(){
   //Set Pwm 8KHz
   TCCR1A = _BV(WGM10);
   TCCR1B = _BV(CS11) | _BV(WGM12);
   TCCR2A = _BV(WGM21) | _BV(WGM20);
   TCCR2B = _BV(CS21);
   // Setup encodeur moteur1
   attachInterrupt(Encoder_1.getIntNum(), isr_process_encoder1, RISING);
   Encoder_1.setPulse(9);
   Encoder_1.setRatio(39.267);
   Encoder_1.setPosPid(1.8,0,1.2);
   Encoder_1.setSpeedPid(0.18,0,0);
   // Setup encodeur moteur2
   attachInterrupt(Encoder_2.getIntNum(), isr_process_encoder2, RISING);
   Encoder_2.setPulse(9);
   Encoder_2.setRatio(39.267);
   Encoder_2.setPosPid(1.8,0,1.2);
   Encoder_2.setSpeedPid(0.18,0,0);
}

void _delay(unsigned int milliseconds){
   unsigned long startTime = millis();
   while(millis() - startTime < milliseconds) _loop();
}
    
void _loop(){
   Encoder_1.loop();
   Encoder_2.loop();
}
```

Exemple de programme : avancer 1s et s'arrêter 1s.

```Arduino
void loop() {
   _loop();

   Encoder_1.runSpeed(100);
   Encoder_2.runSpeed(-100);
   _delay(1000);
   Encoder_1.runSpeed(0);
   Encoder_2.runSpeed(0);
   _delay(1000);
}
```

[[documentation de la classe MeEncoderOnBoard|http://learn.makeblock.com/Makeblock-library-for-Arduino/class_me_encoder_on_board.html]]

## Capteurs ultrasons et de suivi de ligne

Voir la [[documentation du robot mBot|robot-mbot]]

## Capteur de son

Déclaration :
```
MeSoundSensor soundsensor(14);
```

Lire l'intensité sonore :
```
soundsensor.strength()
```