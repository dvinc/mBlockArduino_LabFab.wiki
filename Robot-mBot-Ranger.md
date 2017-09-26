# Utilisation du mBot ranger

## Moteurs / encodeurs		
La gestion des moteurs est différente avec le mBot Ranger. Celui ci est équipé de moteurs avec encodeurs. Les encodeurs permettent de mesurer la rotation des des roues. Ils permettent aussi l’asservissement des roues en vitesse ou en position.
L’asservissement permet de s’assurer de rotation définie des roues, malgré les différentes perturbations : niveau de batterie, pente, frottements…

- utilisation directe des moteurs (commande en tension)	:
Il est possible de commander directement la valeur de PWM envoyée aux moteurs, comme avec les robots mBot. La commande est setMotorPwm(valeur)

- utilisation des moteurs avec asservissement

L’asservissement permet de commander le moteur pour une vitesse de rotation précise (asservissement en vitesse), ou pour effectuer un nombre de tours précis (asservissement en position). La mise en place est un peu pus complexe.

L’asservissement utilise :

- le décompte des impulsions fournies par les roes codeuses pour mesurer la rotation des roues,

- un régulateur PID (proportionnel, intégral, dérivée) pour le contrôle de la tension envoyée au moteur.

### Mise en place		

Il faut donc s’assurer que ces deux fonctions sont toujours actives dans le programme Arduino que l’on écrit.
Pour gérer le décompte des impulsions, on utilise les interruptions (petites fonctions déclenchées sur un événement tel que le changement d’état d’une entrée). On écrit donc un « gestionnaire d’interruption » pour chacun des encodeurs, et on le connecte à l’interruption correspondante dans le setup().

Le régulateur PID compare régulièrement la vitesse / position réelle de la roue et la valeur demandée (consigne). Il en déduit alors la valeur de PWM à appliquer au moteur. Ce calcul doit se faire très régulièrement, et est déclenché par la fonction encoder.loop(). Il est logique de l’appeler dans la fonction loop(), cependant, si la boucle utilise des délais, l’asservissement ne sera pas mis à jour pendant le temps d’attente. Ceci peut poser des problèmes d’asservissement erratique lors de délais (le moteur reste bloqué à le même vitesse le temps du délai).

Pour que l’asservissement continue à s’effectuer, on réimplémente une fonction _delay(), qui appelle la fonction _loop() tout le temps de l’attente. _loop() est également appelée depuis la boucle principale (loop()). On placera dans _loop() toutes les fonctions devant être appelée continuellement, donc ici encoder.loop()

### Utilisation		

TODO!!!!
