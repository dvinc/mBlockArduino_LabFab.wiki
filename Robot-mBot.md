# Utilisation du robot mBot

Inclure la bibliothèque suivante:
``
#include "MeMCore.h
``

## Moteurs

Déclarer les deux moteurs connectés à la carte du robot:
``
MeDCMotor moteur1(M1);
MeDCMotor moteur2(M2);
``

La commande des moteurs se fait en PWM, on ne contrôle que la tension envoyée, de -255 (100% en négatif) à 255 (100% en positif).
Exemples: 
- moteur1 à fond: ``moteur1.run(255);``
- moteur2 à moitié, en sens inverse: ``moteur2.run(-128);``

Arrêt des moteurs: deux méthodes, équivalentes
- soit ``moteur1.stop();`` 
- soit ``moteur1.run(0);``

## Télémètre ultrasons



## Capteurs de suivi de ligne

