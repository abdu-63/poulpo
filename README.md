# Poulpo

Poulpo est une application web pour réviser le TP3 Cassandra (EcoTrack), le cours 2 sur le modèle clé-valeur et le TDTP2 Redis, le cours 4 sur le modèle document et le TP4 MongoDB, le cours 5 sur le modèle graphe et le TP5 Neo4j, la POO Java, la révision EcoTrack (Redis et Cassandra) et le Machine Learning, dans une interface façon Duolingo. Elle s'organise en cours : NoSQL, Java et Machine Learning. Un sélecteur en haut de l'accueil permet de changer de cours.

L'application est en ligne sur [poulpo.vercel.app](https://poulpo.vercel.app).

Tout tient dans un seul fichier : `index.html`. Pas de build, pas de dépendance, pas de framework, pas de serveur obligatoire. Une petite coque PWA (manifeste, service worker, icônes) permet de l'installer sur l'écran d'accueil et de la relancer hors ligne.

## Contenu

- **56 leçons** : 5 pour le TP3 Cassandra, 6 pour le cours Documents et le TP4 MongoDB, 10 pour le cours Graphe et le TP5 Neo4j, 4 pour le cours Redis et le TDTP2, 2 pour la révision EcoTrack (Redis et Cassandra), 11 pour le cours de POO Java, 1 pour l’examen de POO, 7 pour les TP Java et 10 pour le Machine Learning.
- **TP3 Cassandra** : 5 modules (Keyspace & tables, Insérer & mettre à jour, Collections & suppressions, Lire & timestamps, Théorie & commandes) avec 5 à 6 exercices chacun, dont une commande à saisir ou à reconstituer en blocs ; les questions de cours restent en tête.
- **329 exercices** : 248 QCM (dont 7 à réponses multiples), 21 réponses à taper, 60 exercices de blocs.
- **96 questions de cours** : elles passent en tête de chaque leçon, avant les exercices techniques. Une pastille `Nouveau` signale les leçons déjà validées qui ont reçu ces questions.
- **Cours NoSQL** : 27 modules (5 Cassandra, 6 MongoDB, 10 Graphe, 4 Redis, 2 EcoTrack). La v43 avait resserré le cours à 21 modules ; la v47 ajoute 6 modules Neo4j pour couvrir le TP5 et l’examen. Le module d'examen de POO garde ses 20 questions. Les leçons validées, l'XP et la série sont conservées ; les identifiants existants ne changent pas.
- **Sélecteur de cours** : en haut de l'accueil, un bouton ouvre la liste des cours. Le cours actif est sélectionné, les cours sans contenu sont marqués « Bientôt ». L'accueil, l'examen et la révision se limitent au cours choisi.
- **Neuf parcours** : Cassandra, Documents, Graphe, Redis et EcoTrack · Révision dans le cours NoSQL, POO · Java, TPs · Java et POO · Examen dans le cours Java, et ML · ECE Lyon dans le cours Machine Learning. Les parcours débloquent leurs leçons une à une, avec 5 cœurs par leçon ; POO · Examen est un module unique, accessible directement et noté sur 20.
- **Graphe et Neo4j** : 10 modules sur le modèle orienté graphe et le TP5. Ils couvrent les nœuds, arêtes, labels et propriétés, l’index-free adjacency, Cypher (`CREATE`, `MATCH`, `WHERE`, `RETURN`, `MERGE`, contraintes), la modélisation EcoTrack, la création des nœuds et des relations avec `UNWIND`, les requêtes de lecture et les filtres, les parcours d’exposition et de risque, les relations porteuses de propriétés, les chemins variables, `shortestPath`, `NOT EXISTS`, `collect`, les agrégats, puis le choix graphe / document / architecture hybride. Les panneaux « Rappel du cours » et « Énoncé du TP » reprennent le schéma, les jeux de données et les résultats attendus du TP5.
- **Redis et TDTP2** : 4 modules sur le modèle clé-valeur et le TP2. Ils couvrent les types String, List, Set, ZSet et Hash, l’index manuel par ville et par capteur, l’expiration (`EXPIRE`, `TTL`, `PERSIST`, `EXPIREAT`), les commandes de la fiche utilisateur et Redis Cluster (16 384 hash slots, hachage, persistance).
- **TPs Java** : un parcours dédié au fil rouge des TP1 à TP6 du parc d’ordinateurs. Chaque leçon reprend l’énoncé du TP dans un panneau « Énoncé du TP » et les exercices qui s’y rapportent : classe Computer, héritage, toString, collections et partitions, classe abstraite, interfaces.
- **Machine Learning** : 10 leçons sur la carte de l’IA, les trois familles, le cycle d’un projet, la préparation, la régression, la classification, les arbres, K-Means, la validation croisée et le projet. Le contenu suit `CARTE_ML.pdf` et les séances S05R à S07R, en reprenant les bases des séances 1 à 4 (préparation, régression, classification) ; les notions retirées (ACP, score de silhouette, recherche d’hyperparamètres) ne sont pas exercées, et les forêts/boosting restent de la culture générale. La carte mémo du projet rappelle les métriques imposées : RMSE pour les prix, rappel pour la fraude, F1 pour la résiliation.
- **Révision EcoTrack** : 2 leçons et 10 exercices dans le cours NoSQL, sur Redis (clé-valeur, TTL, types, index manuel, hash slots) et Cassandra (partition, clustering, RF, QUORUM, coordinateur, modélisation). Les questions sont adaptées du support de révision EcoTrack Academy.
- **Examen de POO** : un parcours séparé du cours Java, avec un module de 20 questions sur les classes, les visibilités, l’abstraction, les interfaces, la surcharge et la redéfinition. Trois questions acceptent plusieurs réponses, cochées comme des cases à cocher ; la correction exige l’ensemble exact. À la fin, une note sur 20 qui ne compte que la première réponse à chaque question : une question remise après une erreur ne rapporte pas son point. Aucun cœur n’est retiré et le module reste accessible directement.
- **Mode libre** : débloque toutes les leçons, même celles situées après une leçon non validée. Le réglage est conservé dans le navigateur.
- **Examen blanc** : jusqu’à 20 questions tirées au hasard dans le cours sélectionné, note sur 20 et record personnel par cours. Le bouton est fusionné avec « Réviser » quand des erreurs attendent : la partie droite lance la révision, la partie gauche l’examen. Sous le bouton, « Chapitres de l’examen » permet d’exclure un parcours, par exemple les TPs Java ; le choix est conservé par cours.
- **Modes 100 % écrit / 100 % blocs** : un format qui s'applique aux questions des 56 modules, sans créer une session unique. Chaque module garde son nombre de questions ; les QCM deviennent des réponses à taper ou des mots à ordonner, les commandes changent de format. Les QCM à réponses multiples restent des QCM. Réglable depuis les paramètres. L'examen blanc, la révision et le module POO · Examen restent en format normal.
- **Sauter une question** : le bouton rouge SKIP, à droite du bouton principal, affiche la correction, donne 0 point, envoie la question dans la révision et ne retire pas de cœur.
- **Révision des erreurs** : les questions ratées de tous les modules du cours sélectionné reviennent dans une session dédiée, accessible depuis la partie droite du bouton d’examen.
- **Scripts CQL et MQL** : une fois un parcours terminé, l'application génère le script complet correspondant, prêt à copier.
- **Sauvegarde locale** : progression, XP, série et erreurs dans le navigateur. Une leçon quittée en cours est reprise automatiquement, avec sa position, ses cœurs et la réponse en cours.
- **Installation PWA** : icône sur l'écran d'accueil, lancement en plein écran et démarrage hors ligne grâce au service worker.
- **Transfert entre appareils** : code `PLP1…` à copier-coller, sans compte ni serveur. Les anciens codes `ECO1…` restent acceptés.
- **Synchronisation cloud optionnelle** : si la page est hébergée dans un artifact claude.ai, la progression se synchronise via `window.claude`.
- **Confort** : thème sombre automatique, taille de texte réglable, animations (confettis, blocs, cœurs, progression) réduites si demandé, navigation clavier et glisser-déposer tactile.

## Lancer l'application

Le plus simple :

```sh
open index.html
```

Ou avec un petit serveur local, utile pour tester le presse-papiers et la persistance dans des conditions proches de la production :

```sh
python3 -m http.server 8000
# puis http://localhost:8000
```

Une fois chargée en `http(s)`, l'application se relance hors ligne grâce au service worker. En `file://`, elle fonctionne mais sans installation ni cache hors ligne. Les polices Google Fonts ont des fallbacks système si le réseau est absent.

## Installer l'application

**iPhone / iPad**

1. Ouvrir [poulpo.vercel.app](https://poulpo.vercel.app) dans Safari.
2. Toucher Partager, puis « Sur l'écran d'accueil » et « Ajouter ».
3. Lancer Poulpo depuis l'icône : l'application s'ouvre en plein écran, sans barre d'adresse.

**Android**

Menu de Chrome, puis « Installer l'application » (ou « Ajouter à l'écran d'accueil »).

L'application installée conserve sa progression dans son propre stockage. Sur iPhone, ce stockage est isolé de Safari : pour retrouver une progression existante, génère un code `PLP1` dans Safari (Paramètres › Sauvegarde et appareils), puis importe-le dans l'application installée. Une fois installée, l'application se met à jour à chaque lancement en ligne.

## Vérifier le contenu

Un contrôle statique vérifie la syntaxe JavaScript, la structure des leçons, la cohérence des exercices, les clés de stockage, la coque PWA et l'absence d'évaluation dynamique :

```sh
node scripts/verify.mjs
```

Le script échoue si un exercice n'a pas exactement un type de réponse, si un QCM pointe hors de ses options, si une réponse vide existe, si une question de cours n'est pas un QCM avec un `cv` valide, si une leçon de saisie ou de blocs n'a pas d'énoncé `SP`, si le tableau des énoncés et rappels ne correspond plus aux leçons, si la constante `VERSION` est absente ou invalide, ou si le cache du service worker ne suit pas `VERSION`. Il avertit aussi si une bonne réponse dépasse de 10 caractères la plus longue des autres options : la longueur ne doit pas trahir la réponse.

## Structure

```text
.
├── index.html              # application complète : HTML, CSS, JS et contenu
├── manifest.webmanifest    # manifeste PWA : nom, icônes, mode standalone
├── sw.js                   # service worker : cache hors ligne de la coque
├── icons/                  # icônes PWA, maskable et apple-touch-icon
├── scripts/
│   └── verify.mjs          # vérification statique du contenu
├── .agents/
│   └── skills/             # skills projet pour les agents de code
├── .github/
│   └── workflows/
│       └── verify.yml      # vérification automatique sur GitHub
├── AGENTS.md               # consignes complètes pour les agents IA
├── CONTRIBUTING.md         # règles pour contribuer
├── README.md
├── .editorconfig
├── .gitignore
└── .nojekyll
```

Les références visuelles (`ressources/`) restent locales : elles sont ignorées par Git et ne sont pas chargées par l'application. Le contenu Machine Learning est intégré directement dans `index.html`.

## Modèle de contenu

Les leçons vivent dans le tableau `L` de `index.html`. Chaque leçon a un nom, une icône, une liste d'exercices et un énoncé optionnel (« Énoncé du TP » pour les TP NoSQL et Java, « Rappel du cours » pour les cours de POO Java, Graphe et Redis, « Carte mémo » pour Machine Learning et le parcours EcoTrack · Révision). Le champ optionnel `c` la rattache à un parcours ; sans lui, elle appartient au parcours Cassandra. Les parcours sont déclarés dans `TR` avec leur cours parent (`co`), et les cours dans `COURSES`. Le cours NoSQL regroupe Cassandra, Documents, Graphe, Redis et EcoTrack · Révision ; le cours Java porte les parcours POO · Java, TPs · Java et POO · Examen ; le cours Machine Learning porte le parcours ML · ECE Lyon.

```js
{
  n: "Keyspace",
  ic: "database",
  ex: [
    {
      q: "Quelle stratégie de réplication pour un keyspace de TP sur un seul nœud ?",
      o: ["SimpleStrategy", "NetworkTopologyStrategy", "LocalStrategy", "RandomStrategy"],
      a: 0,
      e: "SimpleStrategy suffit pour un seul datacenter (ici replication_factor = 1)."
    }
  ]
}
```

Trois formes d'exercice, exclusives l'une de l'autre :

| Champ | Type | Réponse attendue |
| --- | --- | --- |
| `o` + `a` | QCM | index de la bonne option dans `o` |
| `o` + `a` tableau | QCM multiple | indices des bonnes options dans `o` |
| `t` | texte ou tableau de textes | réponse tapée, comparée sans casse ni espaces |
| `b` + `x` | blocs | suite ordonnée de `b`, avec `x` comme intrus |

Le champ `e` contient l'explication affichée après correction. Une question de cours porte en plus `co: 1` et `cv: <version>` : elle est affichée en tête de la leçon et déclenche la pastille `Nouveau` si la leçon était déjà validée. Un QCM dont la réponse dépend de l'énoncé du TP ou de la carte mémo porte `ctx: 1` : le panneau reste visible, y compris en mode 100 % écrit. `AGENTS.md` détaille les invariants à respecter avant de modifier le contenu.

## Progression et sauvegarde

| Clé | Contenu |
| --- | --- |
| `cassduo` | progression complète : `done`, `xp`, `streak`, `last`, `bests`, `wr`, `seen` |
| `cassduo_ui` | préférences : taille de texte, mode libre, format des leçons et cours sélectionné |
| `data/users/<id>/progress` | document cloud, uniquement si `window.claude` est disponible |

Les clés `cassduo` et `cassduo_ui` gardent leur nom historique : les renommer casserait les progressions existantes.

Le code de sauvegarde `PLP1.<base64url>.<somme>` contient les leçons validées, l'XP, la série, les records par cours, les identifiants d'exercices à revoir et les versions de contenu déjà vues (`seen`). L'ancien préfixe `ECO1` reste accepté à l'import. La somme est un contrôle d'intégrité, pas une sécurité. À l'import, le code est validé puis fusionné sans jamais écraser une progression plus avancée.

## Déploiement

Le site est déployé sur Vercel : [poulpo.vercel.app](https://poulpo.vercel.app). Il est entièrement statique et peut aussi être servi depuis GitHub Pages, Netlify ou n'importe quel hébergeur de fichiers. Le fichier `.nojekyll` évite le traitement Jekyll sur GitHub Pages. Le manifeste et le service worker sont servis tels quels : aucune configuration serveur particulière n'est nécessaire.

Aucune variable d'environnement, aucun secret et aucune étape de build ne sont nécessaires.

## Accessibilité

- Cibles tactiles d'au moins 44 px, focus visible, libellés ARIA sur les boutons icône.
- Navigation complète au clavier : `Entrée` valide, flèches gauche/droite réordonnent les blocs, `Retour arrière` retire un bloc, `Échap` annule un glisser.
- Animations désactivées avec `prefers-reduced-motion`.
- Les corrections sont annoncées aux lecteurs d'écran avec `role="status"` et `aria-live="polite"`.
- Thème sombre automatique avec `prefers-color-scheme`.
- Sélecteur de cours utilisable au clavier : `Échap` ferme le panneau et le focus reste piégé dans la boîte de dialogue.
- Taille de texte réglable de 90 % à 130 %.
- Zoom navigateur non bloqué.

## Limites connues

- Les anciens QCM du parcours Cassandra gardent leur réponse en position 0 (`a: 0`) ; les QCM ajoutés, côté Cassandra, Documents, Graphe, Redis, Java et Machine Learning, varient les positions. Les options sont mélangées à l'affichage. Toutes les options d'un QCM sont calibrées pour que la bonne réponse ne soit pas repérable à sa longueur.
- Le format 100 % écrit / 100 % blocs convertit les questions des leçons à la volée : un QCM devient une réponse à taper ou des mots à ordonner, une commande change de format. Les QCM à réponses multiples font exception et restent des QCM, sans étiquette de format. L'examen blanc, la révision et le module POO · Examen restent en format normal.
- Le module **POO · Examen** affiche une note sur 20 à la fin, calculée sur les premières réponses : une question remise après une erreur ne rapporte pas son point. Il reste sans cœurs et sans modifier le record de l'examen blanc. Il est marqué d'un badge « Examen » et vit dans son propre parcours.
- Le mode libre débloque les leçons, pas les boutons « Mon script CQL/MQL », qui restent liés à la validation complète du parcours.
- Le TP4 range les coordonnées GeoJSON en `[lat, lon]`, alors que le standard attend `[lon, lat]`. L'application suit l'ordre du TP et le rappelle dans les énoncés.
- Les trois `INSERT` complets (stations, mesures, events) se reconstruisent par blocs et non en saisie libre : la comparaison de chaîne exacte est trop punitive sur des collections imbriquées. La saisie reste utilisée sur les `UPDATE`, `DELETE` et `SELECT`.
- L'XP gagné pendant un examen blanc n'est pas ajouté au total permanent.
- Sur iPhone, l'application installée possède un stockage isolé de Safari : la progression se transfère avec un code `PLP1`.
- Le service worker ne s'active qu'en `https` ou `localhost`. En `file://`, l'application fonctionne, mais sans installation ni cache hors ligne.
- Les polices viennent de Google Fonts ; le rendu reste correct hors ligne grâce aux fallbacks, et les fichiers déjà visités sont mis en cache par le service worker.

## Contribuer

Lire `CONTRIBUTING.md` pour les règles humaines et `AGENTS.md` pour les conventions destinées aux agents de code. Avant toute proposition :

```sh
node scripts/verify.mjs
```

## Auteur

- GitHub : [abdu-63](https://github.com/abdu-63)
- Instagram : [@abdu.plt](https://www.instagram.com/abdu.plt/)
- LinkedIn : [Rahman Palta](https://www.linkedin.com/in/rahman-palta)
