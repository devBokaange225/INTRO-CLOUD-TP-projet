# TP3 — Une application multi-services avec Docker Compose

**Cours :** Introduction au Cloud Computing — L3 SI  
**Séance :** 4 — Applications multi-services, stockage objet et microservices  
**Sujet :** API + PostgreSQL + MinIO avec Docker Compose  
**Étudiant / binôme :** ANGE-BOKA  
**Environnement :** Windows 11, VirtualBox, Ubuntu Server, Docker Compose  
**Date des manipulations documentées :** 25 Novembre 2026


###  REPONSE AUX QUESTIONS 

##  Partie 1 

**Question 1.  Quels sont les noms des trois conteneurs ? D'où vient le préfixe `tp3` ?**

Les conteneurs sont `tp3-api-1`, `tp3-db-1` et `tp3-minio-1`. Docker Compose construit généralement le nom à partir du nom du projet, du service et d'un numéro d'instance. Le préfixe `tp3` correspond au nom du projet Compose, déduit du dossier ou fixé explicitement.

**Question2.  Quelles adresses IP ont les trois services sur `tp3_default` ? À quelle adresse `db` se résout-il depuis l'API ?**

Chaque conteneur reçoit une adresse IP privée propre au réseau Docker. Les adresses numériques exactes ne sont pas présentes dans les sorties conservées ; elles ne sont donc pas inventées ici. Depuis l'API, le nom `db` est résolu par le DNS intégré de Docker vers l'adresse IP du conteneur PostgreSQL. L'application doit utiliser `db:5432` plutôt qu'une adresse IP susceptible de changer.

**Question 3.  Le port 5432 est-il joignable depuis la VM ? Pourquoi ? Est-ce un bon choix de sécurité ?**

Le port 5432 n'est pas publié sur l'hôte dans la configuration cible. Il reste accessible aux services du réseau Docker autorisés, notamment à l'API, mais pas directement via un port publié sur la VM. C'est un meilleur choix de sécurité : la base n'est pas exposée inutilement à l'extérieur. Cela reprend le principe des sous-réseaux privés dans le cloud, où les bases de données restent dans un réseau privé et ne sont accessibles que depuis les composants applicatifs autorisés.

**Q4. À quoi servent le `healthcheck` et `service_healthy` ? Que pourrait-il se passer sans eux ?**

Le `healthcheck` vérifie que PostgreSQL est réellement prêt à accepter des connexions. `depends_on` avec `condition: service_healthy` retarde le démarrage de l'API jusqu'à ce que la base soit déclarée saine. Sans cette condition, l'API pourrait démarrer trop tôt, échouer lors de sa connexion initiale et nécessiter un redémarrage ou une logique de nouvelle tentative.


##  Partie 2 — Vérifier la persistance

**Question 1.  Que se passe-t-il avec `down` puis `down -v` ?**

| Élément | `docker compose down` | `docker compose down -v` |
|---|---|---|
| Conteneurs | Supprimés | Supprimés |
| Réseau Compose | Supprimé | Supprimé |
| Volumes nommés | Conservés | Supprimés |
| Ligne `bonjour TP3` | Conservée après redémarrage | Perdue après suppression du volume |

**Q2. Où se trouvent les données PostgreSQL ? Quel est l'équivalent cloud ?**

Les données sont conservées dans le volume Docker monté dans le répertoire de données de PostgreSQL. Sur la VM, le point de montage observé était `/var/lib/docker/volumes/tp3_db-data/_data`. Dans le cloud, l'équivalent conceptuel est un volume de stockage bloc persistant attaché à une instance ou à un service de calcul.

**Q3. Pourquoi ne faut-il jamais lancer `down -v` en production sans sauvegarde ?**

Parce que l'option `-v` supprime les volumes associés au projet. Elle peut donc détruire les données de la base et les objets stockés. En production, il faut disposer de sauvegardes vérifiées et d'une stratégie de restauration avant toute opération destructive.


## 7. Partie 3 — Brancher l'API sur PostgreSQL et MinIO


**Q1. Pourquoi ajouter un UUID devant le nom ? Que se passerait-il avec deux fichiers `photo.jpg` ?**

L'UUID fournit une clé pratiquement unique pour chaque objet. Deux fichiers portant le même nom peuvent ainsi être stockés sans écraser le même objet dans le bucket. Le nom original reste conservé dans les métadonnées pour l'affichage.

**Q2. Que trouve-t-on dans PostgreSQL et dans MinIO ? Pourquoi ne pas stocker directement le fichier dans la base ?**

PostgreSQL contient les métadonnées : identifiant, nom d'origine, clé de stockage, taille et date de dépôt. MinIO contient le fichier lui-même sous forme d'objet. Séparer les deux permet d'utiliser une base relationnelle pour les recherches et les relations, et un stockage objet adapté aux fichiers binaires volumineux, plus évolutif et compatible avec les interfaces S3.

**Q3. Quelles lignes changer pour utiliser Amazon S3 à la place de MinIO ? Et dans Compose ?**

Dans le code, il faut principalement remplacer la valeur de `S3_ENDPOINT` par l'endpoint du service S3 choisi et fournir les identifiants/permissions adaptés. Le code utilise déjà `boto3`, client compatible avec l'API S3. Dans Compose, il faut retirer le service MinIO local et ses paramètres/volume, puis configurer l'API avec l'endpoint et les variables nécessaires à Amazon S3. En production AWS, il est préférable d'utiliser un rôle IAM plutôt que des clés statiques.

**Q4. Pourquoi `initialiser()` attend-elle la base et le stockage même avec `depends_on` ?**

`depends_on` ordonne le démarrage des services, mais ne garantit pas à lui seul que chaque service tiers accepte déjà toutes les opérations nécessaires. La fonction `initialiser()` effectue des tentatives répétées, crée la table et vérifie/crée le bucket. Cette attente améliore la robustesse au démarrage.


## 8. Partie 4 — Sortir les secrets et nettoyer


**Q1. Que montre `docker compose config` à la place de `${POSTGRES_PASSWORD}` ? Le secret a-t-il disparu ?**

Compose remplace la variable par sa valeur résolue provenant de l'environnement ou du fichier `.env`. Le secret n'a donc pas disparu de la machine : il a été déplacé hors du fichier Compose et doit être protégé localement. Il ne doit pas être exposé dans les sorties copiées dans le dépôt.

**Q2. Citez deux solutions plus sûres qu'un fichier `.env` pour gérer les secrets dans le cloud.**

Deux solutions sont :
1. AWS Secrets Manager ou un service équivalent de gestion centralisée des secrets.
2. Azure Key Vault ou Google Secret Manager, selon le fournisseur cloud.

On peut également utiliser des rôles et identités managées pour éviter de stocker des clés d'accès permanentes dans le code.



## 11. Livrables à déposer sur Git

Le sujet demande au minimum `TP3.md`, `docker-compose.yml`, `.gitignore` et le dossier `api/`. Le fichier `.env` doit rester exclu du dépôt.
