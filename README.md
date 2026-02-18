# TP4 - R405  
# Automatisation et supervision sous Linux  

---

# EXERCICE 1 — Analyse des processus système

---

## 1. Comptage des processus actifs

Pour déterminer le nombre total de processus actuellement en cours d’exécution sur la machine, la commande suivante a été utilisée :

```bash
ps -ef | wc -l
```

### Résultat observé :

```
217
```

La première ligne affichée correspond à l’en-tête des colonnes (UID, PID, PPID, etc.).  
Le nombre réel de processus actifs est donc :

**216 processus**

### Commentaire

Chaque processus correspond à un programme en fonctionnement.  
Sous Linux, l’ensemble du système repose sur la gestion des processus, y compris les services internes.

---

## 2. Processus appartenant à mon utilisateur

Commande utilisée :

```bash
ps -f -u user1
```

Cette commande permet d’afficher tous les processus exécutés par l’utilisateur `user1`, avec un affichage détaillé comprenant :

- Le PID  
- Le PPID  
- Le temps CPU  
- La commande associée  

### Commentaire

Cette commande permet d’identifier précisément les programmes lancés par un utilisateur spécifique.

---

## 3. Nombre de processus appartenant à root

Commande utilisée :

```bash
ps -f -u root | wc -l
```

### Résultat :

```
131
```

En excluant la ligne d’en-tête :

**130 processus appartiennent à l’utilisateur root**

### Commentaire

L’utilisateur root exécute généralement un grand nombre de processus car il est responsable des services système essentiels.

---

## 4. Processus avec le PID le plus faible

Les PID sont attribués de manière croissante au démarrage du système.

Résultat observé :

```
root           1       0  0 08:50 ?        00:00:02 /sbin/init
```

Le processus ayant le PID le plus faible est :

```
/sbin/init
```

### Commentaire

Le PID 1 correspond au processus d’initialisation du système.  
Il est lancé au démarrage et constitue le parent de nombreux autres processus.

---

## 5. Surveillance en temps réel avec `top`

Commande utilisée :

```bash
top
```

Cette commande permet d’obtenir une vue dynamique de l’utilisation des ressources système.

---

### Mémoire disponible

Extrait observé :

```
MiB Mem : 7758,4 total, 3678,0 libre, 2213,4 utilisée, 1866,9 buff/cache
MiB Swap: 32768,0 total, 32768,0 libre, 0,0 utilisée
```

Le système dispose d’environ :

- 7,7 Go de mémoire RAM totale  
- 3,6 Go de mémoire libre  
- Aucun espace swap utilisé  

### Commentaire

La mémoire cache optimise les performances en conservant temporairement certaines données en RAM.  
La mémoire swap est utilisée comme extension de la RAM lorsque celle-ci est saturée.

---

### Processus utilisant le plus de CPU

Extrait :

```
3214 riad  20  0 2723456 223876 111676 S  11,9  2,8  2:26.80 Isolated Web Co
```

Le processus consommant le plus de ressources processeur est :

```
Isolated Web Co
```

### Commentaire

Ce processus est associé au navigateur Firefox.  
Il permet l’isolation des contenus web afin d’améliorer la sécurité et la stabilité.

---

## 6. Affichage hiérarchique avec `pstree`

Commande utilisée :

```bash
pstree
```

Exemple obtenu :

```
xfce4-terminal─┬─bash───pstree
               └─2*[{xfce4-terminal}]
```

### Commentaire

La commande `pstree` affiche les processus sous forme arborescente.  
Elle permet de visualiser les relations parent/enfant entre les différents programmes en cours d’exécution.

---

# EXERCICE 2 — Codes de retour des commandes

---

## 1. Vérifier le statut de la dernière commande

Commande :

```bash
echo $?
```

### Résultat :

```
0
```

### Commentaire

Un code de retour égal à 0 indique que la commande s’est exécutée correctement.  
Tout autre code signale une erreur.

---

## 2. Définir un code de sortie dans un script

Dans un script shell, on utilise la commande :

```bash
exit <code>
```

Exemple :

```bash
exit 0   # succès
exit 1   # erreur
```

### Commentaire

Le code de sortie permet d’indiquer explicitement si le script s’est terminé correctement ou non.

---

## 3. Ping vers un nom inexistant

Commande :

```bash
ping toto
echo $?
```

### Résultat :

```
ping: toto: Nom ou service inconnu
2
```

### Commentaire

Le code retour 2 correspond à une erreur de résolution de nom (DNS).

---

## 4. Ping vers une machine éteinte

Commande :

```bash
ping -c 1 192.168.52.2
echo $?
```

### Résultat :

```
Destination Host Unreachable
1
```

### Commentaire

Le code 1 indique que la machine est inaccessible sur le réseau.

---

# EXERCICE 3 — Supervision réseau automatisée

---

## Objectif

Mettre en place un script permettant de :

- Tester la connectivité réseau toutes les 60 secondes  
- Envoyer deux requêtes ping  
- Enregistrer le résultat dans un fichier log  

---

## 1. Script de supervision

Fichier : `test-reseau.sh`

```bash
#!/bin/bash

LOG_PATH="/var/log/monitoring-reseau.log"
TARGET="www.iutv.univ-paris13.fr"
DELAY=60

while true
do
    CURRENT_DATE=$(date "+%Y-%m-%d %H:%M:%S")

    if ping -c 2 "$TARGET" > /dev/null 2>&1
    then
        RESULT="CONNEXION OK"
    else
        RESULT="CONNEXION ECHEC"
    fi

    echo "[$CURRENT_DATE] --> $RESULT" >> "$LOG_PATH"

    sleep "$DELAY"
done
```

---

### Rendre le script exécutable :

```bash
sudo chmod +x test-reseau.sh
```

### Lancer le script :

```bash
sudo ./test-reseau.sh
```

### Consulter le journal :

```bash
cat /var/log/monitoring-reseau.log
```

---

## 2. Création du service système 

L'objectif est de mettre en place un script d'initialisation dans `/etc/init.d/` pour piloter le script de surveillance réseau de manière automatisée.

### Code du service `/etc/init.d/test-réseau` :

```bash
#!/bin/bash

# Configuration des chemins 
SCRIPT="/home/riad/tp4_automatisation/test-réseau.sh"
PIDFILE="/var/run/test-reseau.pid"

case "$1" in
    start)
        if [ -f $PIDFILE ]; then
            echo "Le service est déjà démarré (PID = $(cat $PIDFILE))."
        else
            # Lancement du script en arrière-plan
            $SCRIPT &
            # Sauvegarde immédiate du PID du processus fils
            echo $! > $PIDFILE
            echo "Service test-reseau demarre."
        fi
        ;;
    stop)
        if [ -f $PIDFILE ]; then
            # Arrêt du processus et nettoyage du fichier témoin
            kill $(cat $PIDFILE)
            rm $PIDFILE
            echo "Service test-reseau arrete."
        else
            echo "Le service n'est pas lancé."
        fi
        ;;
    status)
        if [ -f $PIDFILE ]; then
            echo "Le service test-reseau est demarre (pid = $(cat $PIDFILE))."
        else
            echo "Le service test-reseau est arrete."
        fi
        ;;
    *)
        echo "Usage: $0 {start|stop|status}"
        exit 1
        ;;
esac
```
#### Résultats observés lors des tests du service

Le service a été testé avec l'utilisateur root (via sudo) pour valider les trois actions principales. Voici les comportements constatés :
1. **Démarrage du service (start)**

    Commande : sudo /etc/init.d/test-reseau start

    Observation : * Le terminal affiche le message de confirmation : "Service test-reseau demarre."

        Le fichier /var/run/test-reseau.pid est immédiatement créé et contient le numéro du processus (ex: 5418).

        Sécurité : Si l'on relance la commande une deuxième fois, le script détecte la présence du fichier PID et affiche : "Le service est déjà démarré", empêchant ainsi la création de processus en doublon.

2. **Vérification de l'état (status)**

    Commande : sudo /etc/init.d/test-reseau status

    Observation : * Le script lit le contenu du fichier PID et confirme : "Le service test-reseau est demarre (pid = 5418)".

        La commande ps aux | grep test-réseau.sh confirme que le processus correspondant est bien actif en mémoire.

3. **Arrêt du service (stop)**

    Commande : sudo /etc/init.d/test-reseau stop

    Observation :  Le processus en arrière-plan est arrêté proprement via le signal kill.

        Le fichier /var/run/test-reseau.pid est automatiquement supprimé.

        Le terminal affiche : "Service test-reseau arrete."

        Une vérification ultérieure avec status indique bien que le service est désormais arrêté.



## 3. Automatisation du démarrage (SysVinit)

### Objectif
Configurer le service `test-reseau` pour qu'il s'exécute automatiquement lors du démarrage du système Debian via le mécanisme des liens symboliques dans les répertoires `rc.d`.

### Manipulation effectuée
Utilisation de la commande `ln` pour créer un lien symbolique vers le script d'initialisation dans le niveau d'exécution (runlevel) par défaut :

```bash
sudo ln -s /etc/init.d/test-reseau /etc/rc2.d/S99test-reseau
```

#### Vérification du fonctionnement

Après un redémarrage de la machine (reboot), le bon fonctionnement a été validé par les points suivants :

    Vérification du processus :
    La commande ps aux | grep test-réseau.sh montre que le script est actif avec un nouveau PID dès l'ouverture de session.

    Consultation des logs :
    Le fichier /var/log/test-reseau.log contient des entrées horodatées correspondant à l'heure de démarrage de la machine, prouvant que le service s'est lancé sans intervention manuelle.

    Fichier PID :
    Le fichier /var/run/test-reseau.pid a été automatiquement recréé au boot.
    
# Conclusion

Ce TP a permis :

- D’analyser le fonctionnement des processus sous Linux  
- De comprendre l’utilisation des codes de retour  
- De mettre en place un script de supervision automatisé  
- De configurer un service systemd pour automatiser son exécution  

