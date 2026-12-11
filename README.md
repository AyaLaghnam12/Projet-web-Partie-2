# Plateforme de gestion de projets collaboratifs — partie 2

Prototype web en **PHP, MySQL/MariaDB et JavaScript** : comptes utilisateurs, groupes, projets et tableau de tâches. Ce dépôt est le **point d’entrée de référence du portfolio pour les essais locaux**, car il réunit les sources et le schéma de base de données.

> **Usage local uniquement.** Ce prototype n’est pas prêt pour la production. Le dump contient des données personnelles et des hachages de mots de passe ; ne pas les publier dans une démonstration, une capture ou un nouvel export. L’installation décrite ci-dessous n’a pas été exécutée dans l’environnement de préparation, dépourvu de PHP. Aucun résultat de démonstration ni aucune capture d’écran ne sont revendiqués.

## Deux dépôts, un même projet

| Dépôt | Rôle dans le portfolio |
| --- | --- |
| **Projet-web-Partie-2** — ce dépôt | Version de référence pour installer le schéma et explorer le projet ; tâches filtrées par groupe et projet, mise à jour ciblée d’une tâche. |
| [Plateforme-de-Gestion-des-projet-collaboratif.](https://github.com/AyaLaghnam12/Plateforme-de-Gestion-des-projet-collaboratif.) | Instantané antérieur associé, conservé pour comparaison ; pas de dump SQL dans ce dépôt. Le point final fait partie du nom. |

Ce choix de référence ne signifie pas qu’il s’agit d’une version finalisée : les incompatibilités et les fonctions incomplètes sont détaillées plus bas. Les deux historiques et leurs noms sont conservés.

## Ce que contient réellement le code

| Écran / traitement | Comportement présent et limites |
| --- | --- |
| [Connexion et inscription](myphp/Login.php) | Formulaires envoyés à [home.php](myphp/home.php) et [tah.php](myphp/tah.php), sessions PHP, `password_hash` et `password_verify`. Les icônes sociales et « Forgot password? » sont des liens sans fonctionnalité associée. |
| [Membres](myphp/amis.php) | Création de groupes, ajout direct d’un utilisateur existant par son nom, consultation des membres. Ce n’est pas un système d’invitations par e-mail. |
| [Projets](myphp/projects.php) | Création et liste par groupe, tentative de calcul d’état à partir des tâches. L’affichage de l’état comporte des incohérences ; ce n’est pas un indicateur fiable d’avancement. |
| [Tâches](myphp/tasks.php) | Ajout avec titre, projet, échéance et état ; colonnes `À faire`, `En cours`, `Terminé` ; changements d’état par liens. Il faut sélectionner le groupe **et** le projet pour afficher les tâches. Pas de glisser-déposer des tâches implémenté. |
| [Messages](myphp/messages.php) | Enregistrement et lecture des messages d’un groupe côté PHP. Le [client JavaScript](myphp/scri.js) attend du JSON alors que PHP renvoie du HTML : le parcours interactif est incomplet, pas une messagerie temps réel validée. |
| [Ressources](myphp/resources.php) | Formulaire d’envoi et liste des fichiers de l’utilisateur. Chemins Windows codés en dur et désaccord entre les envois JavaScript et PHP : transfert/téléchargement non portables en l’état. |
| [Administration](myphp/admin.php) | Retrait de membres, changement de rôle et code de suppression de groupe. Les permissions serveur ne sont pas suffisamment contrôlées ; la suppression de groupe n’est pas un parcours fiable. |
| [Tableau de bord](myphp/dashboard.php) | Maquette avec chiffres et données Chart.js écrits en dur, **pas** des statistiques calculées depuis MySQL. Absent du menu de cette partie, mais fichier conservé. |

## Stack et repères

- PHP procédural, sessions et extension `mysqli` ; `get_result()` nécessite le pilote **mysqlnd**.
- MySQL/MariaDB, tables InnoDB et encodage `utf8mb4`. Le dump indique un export MariaDB **10.4.32**, réalisé avec PHP **8.2.12** ; ce sont des repères d’origine, pas une matrice de compatibilité testée.
- HTML, CSS et JavaScript natif ; Boxicons, Google Fonts, Chart.js et jQuery chargés selon les pages depuis des CDN. Certaines icônes/polices/graphiques nécessitent donc Internet.
- Aucun framework, installation Composer ou compilation npm n’est prévu par ces sources.

```text
.
├── README.md
├── utilisateurs.sql       # Schéma ET données historiques ; accès local privé seulement
└── myphp/
    ├── Login.php          # Point d’entrée exact (L majuscule)
    ├── home.php / tah.php # Traitements connexion / inscription
    ├── SB.php             # Accueil après authentification, menu
    ├── amis.php / projects.php / tasks.php
    ├── messages.php / resources.php / admin.php
    ├── upload.php         # Traitement d’envoi des fichiers
    ├── dashboard.php      # Maquette de statistiques
    ├── fecth_projects.php # Ancien auxiliaire incomplet, orthographe conservée
    ├── logout.php
    ├── style.css / *.js
    └── save (1).html       # Document HTML auxiliaire, pas le point d’entrée
```

## Installation locale

### 1. Préparer un environnement isolé

Installer PHP avec `mysqli` et mysqlnd, un serveur MySQL/MariaDB local et son client `mysql`/`mysqladmin` (ou phpMyAdmin). Utiliser une base dédiée à cet essai, sans données réelles ni connexion à une base de production. Les commandes suivantes partent de la racine de ce dépôt.

### 2. Créer et importer la base `utilisateurs`

Le [dump fourni](utilisateurs.sql) crée les tables, leurs index et leurs clés étrangères, **mais ne crée ni ne sélectionne la base**. Il doit être importé une seule fois dans une base vide nommée `utilisateurs`.

```sh
# Remplacer VOTRE_COMPTE_LOCAL par un compte MySQL local autorisé à créer/importer.
# -p demande le mot de passe sans l’inscrire dans la commande.
mysqladmin -u VOTRE_COMPTE_LOCAL -p create utilisateurs
mysql --default-character-set=utf8mb4 -u VOTRE_COMPTE_LOCAL -p utilisateurs < utilisateurs.sql
```

Avec phpMyAdmin : créer/sélectionner une base vide `utilisateurs`, puis **Importer** le fichier `utilisateurs.sql`. Ne pas réimporter par-dessus une installation existante : les tables ne sont pas créées avec `IF NOT EXISTS`.

**Confidentialité :** l’import inclut des comptes, adresses e-mail, messages et autres données historiques. Réserver cette base à une machine locale privée ; ne pas utiliser les comptes importés pour la démonstration. Pour une présentation partageable, préparer séparément une base de démonstration assainie, sans les données historiques. Aucun jeu de données anonymisé n’est fourni ici.

### 3. Adapter toutes les connexions PHP

Il n’existe **ni configuration centrale ni fichier `.env` lu par le code**. Les paramètres de connexion sont intégrés dans chacun des fichiers suivants :

- [home.php](myphp/home.php), [tah.php](myphp/tah.php) ;
- [amis.php](myphp/amis.php), [projects.php](myphp/projects.php), [tasks.php](myphp/tasks.php) ;
- [messages.php](myphp/messages.php), [resources.php](myphp/resources.php), [admin.php](myphp/admin.php), [dashboard.php](myphp/dashboard.php) ;
- [fecth_projects.php](myphp/fecth_projects.php), [upload.php](myphp/upload.php).

Adapter `$server`, `$db_user`, `$db_pass`, `$db_name` aux paramètres de votre base locale. **Dans `amis.php`, ces réglages sont répétés trois fois** : les modifier tous. `upload.php` utilise d’autres noms : `$localhost`, `$dbusername`, `$dbpassword`, `$dbname`. Conserver le nom de base `utilisateurs` pour suivre ces instructions, et utiliser un compte applicatif limité à cette base. Ne pas committer vos identifiants.

### 4. Démarrer uniquement sur la boucle locale

```sh
php -S 127.0.0.1:8000 -t myphp
```

Ouvrir **<http://127.0.0.1:8000/Login.php>**, avec le **L majuscule**. Le répertoire servi est `myphp`, pas la racine contenant le dump SQL. Il n’y a pas d’`index.php` à ouvrir. Le serveur intégré de PHP est destiné au développement, pas à la production ; ne pas ouvrir de tunnel public.

## Schéma fourni et compatibilité

Les sept tables du dump sont utilisées par les pages :

| Table | Données principales |
| --- | --- |
| `users` | Identifiant, nom, e-mail unique, hachage de mot de passe |
| `groupes` | Identifiant, nom et créateur enregistré comme nom d’utilisateur |
| `membres_groupes` | Association utilisateur/groupe, rôle, date d’ajout |
| `projects` | Nom, auteur, groupe, date, colonne `tach_id` |
| `taches` | Titre `tach_nom`, état `tach_etat`, groupe, projet, auteur, échéance `datelim` |
| `messages` | Auteur, groupe, texte, date |
| `ressources` | Groupe, auteur, projet, titre du fichier, chemin enregistré, date |

**Incompatibilité importante :** `projects.tach_id` est `NOT NULL` sans valeur par défaut, alors que l’insertion dans `projects.php` ne renseigne pas cette colonne. La création de projet peut donc échouer en mode SQL strict. Le `SQL_MODE` fixé pendant l’import ne règle pas celui des connexions PHP ultérieures. Ne pas désactiver globalement le mode strict pour masquer ce problème ; le schéma et le code nécessitent une correction coordonnée avant de garantir le parcours complet. Aucune correction de schéma n’est incluse dans cette documentation.

Les relations de `taches` n’ont pas de suppression en cascade : supprimer un groupe/projet référencé peut être refusé. L’auxiliaire `fecth_projects.php` utilise aussi une colonne `groupes.project_id` absente du schéma et une requête mal formée ; ce fichier ne constitue pas une API utilisable.

## Parcours de démonstration locale à essayer

Ce parcours décrit les écrans et les points de contrôle, **pas une exécution réussie**. Il doit rester privé tant que les données historiques n’ont pas été retirées.

1. Ouvrir `Login.php` ; basculer sur **Register**. Créer un nouveau compte fictif (nom sans donnée personnelle, adresse réservée telle que `demo@example.test`, mot de passe choisi localement). Après inscription, le code redirige vers `SB.php`.
2. Dans **Membres**, créer un groupe de démonstration, puis recharger la page : le JavaScript de création ne rafraîchit pas la liste. Avec « Nom du Membre », ajouter au groupe le nom du compte fictif créé. Le créateur n’est pas automatiquement ajouté à `membres_groupes`, alors que plusieurs listes exigent cette association.
3. Ouvrir **Projects**, choisir le groupe et tenter de créer un projet fictif. **Si l’erreur de `tach_id` décrite ci-dessus apparaît, arrêter ce parcours ici** : ne pas présenter la suite comme fonctionnelle ni réutiliser des données historiques pour simuler une réussite.
4. Si un projet a effectivement été créé dans l’environnement local, ouvrir **Tasks**, sélectionner le groupe puis le projet, ajouter une tâche avec échéance et essayer les liens de changement d’état. Vérifier après rechargement ce qui est réellement enregistré.
5. Dans **Messages**, sélectionner le groupe. Le client présente localement un message avant validation de sa persistance et attend un format de réponse incompatible : ne pas se fier à la seule bulle affichée ; recharger pour contrôler l’enregistrement. Ne pas annoncer une fonction temps réel opérationnelle.
6. Pour **Resources**, se limiter à expliquer l’interface : l’envoi utilise un chemin absolu propre à une ancienne machine Windows, les liens ne sont pas des URL de téléchargement portables et le glisser-déposer ne suit pas le même traitement que le formulaire. L’envoi de fichiers n’est pas une démonstration prête à fonctionner.
7. Pour **Admin Panel**, consulter uniquement les données fictives. Les actions d’administration restent un prototype à sécuriser, pas une preuve de contrôle d’accès. Pour quitter réellement la session de démonstration, fermer le contexte de navigation privé : `logout.php` redirige mais ne détruit pas la session.

## Limites de sécurité et précautions de publication

- Les sessions sont utilisées mais les pages ne vérifient pas systématiquement l’authentification, ni les droits sur le groupe/projet demandé. Les filtres de l’interface ne constituent pas une autorisation serveur.
- Des changements de rôle, retraits de membres et changements d’état sont déclenchés par paramètres d’URL, sans protection CSRF. Ne pas exposer ces routes sur Internet.
- Certaines requêtes sont préparées, d’autres interpolent des valeurs ; l’échappement HTML est inégal. Les mots de passe hachés ne rendent pas l’application globalement sûre. Le renouvellement de session à la connexion et l’invalidation à la déconnexion ne sont pas mis en œuvre.
- Les envois de fichiers ne disposent pas d’une validation suffisante du type, du nom et de la taille côté applicatif. Ne jamais tester avec des fichiers sensibles ou exécutables.
- Plusieurs redirections ciblent `login.php` en minuscules, alors que le fichier est `Login.php` : elles peuvent échouer sur Linux. Un mot de passe erroné pour une adresse existante peut aussi conduire à une page sans retour explicite.
- Ne pas publier le dump, des identifiants de base, les chemins privés ou des captures des comptes/messages historiques. Le dépôt contient déjà ces données : un avertissement ne les anonymise pas et ne les retire pas de l’historique. Leur assainissement doit être traité avant toute nouvelle diffusion.

**État de validation :** lecture statique des sources et du SQL ; commandes d’installation proposées mais non exécutées. PHP n’était pas disponible dans l’environnement de préparation : ni serveur, ni import MySQL, ni connexion, ni transfert de fichier, ni capture d’écran n’ont été validés.
