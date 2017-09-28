## Gérer des tâches pendant les délais

Il est parfois nécessaire de continuer à servir des tâches pendant un délai. Si on utilise `delay()`, le microcontrôleur reste à attendre *sans rien faire*. Pour continuer à gérer les tâches ne pouvant pas attendre, on peut procéder comme suit :
- créer une fonction `_loop()` dans laquelle sont exécutées les tâches ne pouvant être retardées
- créer une fonction `_delay()` qui réalise une attente en continuant à servir les tâches de `_loop()`
On appellera la fonction `_loop()` dans la boucle principale Arduino `loop()`, et on remplacera les appels à `delay()` par la nouvelle fonction `_delay()`.
``` Arduino
// Boucle Arduino classique
void loop() {
   // traitement des tâches de fond
   _loop();
   
   // programme séquentiel classique, en remplaçant delay() par _delay()
   _delay(500);
   digitalWrite(13, HIGH);
   _delay(500);
   digitalWrite(13, LOW);
}

// Fonction de délai personnalisée (en millisecondes), qui continue à traiter les tâches de fond
void _delay(unsigned long t) {
   unsigned long start = millis();
   while (start - millis() < t) {
      _loop();
   }
}

// Tâches à exécuter en permanence, même pendant une attente
// (doivent être suffisamment courtes pour ne pas rallonger les délais)
void _loop() {
   // Mettre ici les actions à exécuter même pendant les délais
}
```

## Exécuter des actions à différentes périodes

On a souvent besoin d'effectuer des tâches périodiques, dont les périodes sont différentes. Par exemple, faire clignoter une LED toutes les secondes, mesurer une distance toutes les 100 ms, et mesurer la temperature toutes les 5 secondes.
Le code suivant montre un exemple de réalisation de cet ordonnancement. Attention, dans cette version, la durée de l'ensemble des tâches s'exécutant simultanément doit être inférieure à la plus petite période pour ne pas rater d'échéances.

``` Arduino
unsigned long last_task1 = 0;
unsigned long last_task2 = 0;
unsigned long last_task3 = 0;

void loop() {

   // code à traiter en tâche de fond ici (ou à la fin)

   if (millis() - last_task1 > 100) {
      last_task1 = millis();
      // code de la tâche 1, qui s'execute toutes les 100 ms
   }

   if (millis() - last_task1 > 1000) {
      last_task2 = millis();
      // code de la tâche 2, qui s'execute toutes secondes
   }

   if (millis() - last_task1 > 5000) {
      last_task3 = millis();
      // code de la tâche 3, qui s'execute toutes 5 secondes
   }
}
```

## Gérer une tâche très longue

On est parfois amené à exécuter une tâche très longue, sans vouloir perturber les tâches périodiques et les tâches de fond. Un solution consiste à insérer régulièrement dans le code de la tâche longue des points où les tâches périodiques seront gérées. On protège également la longue tâche contre les exécutions simultanées grâce à une variable drapeau.
``` Arduino
bool long_task_running = false;

unsigned long last_task1 = 0;
unsigned long last_task2 = 0;
unsigned long last_task3 = 0;

void loop() {

   // code à traiter en tâche de fond ici (ou à la fin)

   if (millis() - last_task1 > 100) {
      last_task1 = millis();
      // code de la tâche 1, qui s'execute toutes les 100 ms
   }

   if (millis() - last_task2 > 1000) {
      last_task2 = millis();
      // code de la tâche 2, qui s'execute toutes secondes
   }

   if (!long_task_running && (millis() - last_task3 > 5000)) {
      last_task3 = millis();
      long_task();
   }
}

//  Code d'une tâche longue à exécuter
void long_task() {
   // Autorise une seule exécution simultanée
   if (long_task_running) return;
   // Signale que la tâche est active dans le drapeau
   long_task_running = true;

   // La boucle suivante fait un long calcul...
   float a = 0.0;
   for (int i=0; i<1000; i++) {
      for (int j=0; j<100; j++) {
         a = a + sin(0.1*j);
      }
      // ...on appelle donc loop() régulièrement au milieu du traitement pour s'assurer que les autres tâches sont gérées
      loop();
   }
   Serial.print(a);

   // Signale que la tâche est inactive dans le drapeau
   long_task_running = false;
}
```