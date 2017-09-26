# Utilisation du robot mBot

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

## Télémètre ultrasons

Déclarer le télémètre ultrasons (ici, connecté sur le port numéro 4):

    MeUltrasonicSensor sonar(PORT_4);

Mesurer une distance en centimètres, et stocker le résultat dans la variable ``d``

    float d = sonar.distanceCm();    

## Capteurs de suivi de ligne

Déclarer le capteur infrarouge (ici, connecté sur le port numéro 3):

    MeLineFollower line(PORT_3);

On peut dans le programme demander si chaque coté du capteur détecte blanc ou noir:

    bool lineWhite1 = line.readSensor1(); 
    bool lineWhite2 = line.readSensor2(); 