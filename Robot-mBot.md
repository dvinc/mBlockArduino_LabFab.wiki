# Utilisation du robot mBot

Le mBot possède les caractéristiques suivantes :
- Entrées : capteur de luminosité, bouton, récepteur IR, module télémètre ultrasons, module suivi de ligne
- Sorties : buzzer, LED RGB, transmetteur IR, deux moteurs, ports
- Microcontrôleur basé sur Arduino Uno

![mBot](http://learn.makeblock.com/en/wp-content/themes/makeblock/images/robot/01-mbot.jpg)

Inclure la bibliothèque suivante:

    #include "MeMCore.h

## Moteurs

Déclarer les deux moteurs connectés à la carte du robot:

    MeDCMotor moteur1(M1);
    MeDCMotor moteur2(M2);


La commande des moteurs se fait en PWM, on ne contrôle que la tension envoyée, de -255 (100% en négatif) à 255 (100% en positif).
Exemples: 
- moteur1 à fond: ``moteur1.run(255);``
- moteur2 à moitié, en sens inverse: ``moteur2.run(-128);``

Arrêt des moteurs: deux méthodes, équivalentes
- soit ``moteur1.stop();`` 
- soit ``moteur1.run(0);``

[Documentation de la classe MeDCMotor](http://learn.makeblock.com/Makeblock-library-for-Arduino/class_me_d_c_motor.html)

## Télémètre ultrasons

Déclarer le télémètre ultrasons (ici, connecté sur le port numéro 4):

    MeUltrasonicSensor sonar(PORT_4);

Mesurer une distance en centimètres, et stocker le résultat dans la variable ``d``

    float d = sonar.distanceCm();

[Documentation de la classe MeUltrasonicSensor](http://learn.makeblock.com/Makeblock-library-for-Arduino/class_me_ultrasonic_sensor.html)

## Capteurs de suivi de ligne

Déclarer le capteur infrarouge (ici, connecté sur le port numéro 3):
```
MeLineFollower lineFinder(PORT_3);
```
On peut dans le programme demander si chaque coté du capteur détecte blanc ou noir :
``` Arduino
bool lineWhite1 = lineFinder.readSensor1(); 
bool lineWhite2 = lineFinder.readSensor2(); 
```
On peut également lire simultanément l'état des deux cotés :
``` Arduino
int sensorState = lineFinder.readSensors();
switch(sensorState)
{
    case S1_IN_S2_IN: Serial.print("Deux capteurs sur la ligne"); break;
    case S1_IN_S2_OUT: Serial.print("Capteur 2 hors de la ligne"); break;
    case S1_OUT_S2_IN: Serial.print("Capteur 1 hors de la ligne"); break;
    case S1_OUT_S2_OUT: Serial.print("Deux capteurs hors de la ligne"); break;
    default: break;
}
```

[Documentation de la classe MeLineFollower](http://learn.makeblock.com/Makeblock-library-for-Arduino/class_me_line_follower.html)