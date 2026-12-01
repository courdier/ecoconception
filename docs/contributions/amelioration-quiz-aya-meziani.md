# Amélioration individuelle : des quiz plus pédagogiques et un plan d’action personnalisé

## Groupe

Travail individuel : **Aya MEZIANI**.

Cette documentation concerne uniquement l’amélioration des quiz existants. 

## Langage

**HTML5, CSS3 et JavaScript natif**, dans la continuité des technologies du site. Les fonctions ajoutées réutilisent les composants et l’apparence existants. Le plan d’action utilise l’impression du navigateur pour permettre un enregistrement en PDF.

## Description de la contribution

### Élément amélioré et intérêt de la proposition

- **Pages concernées** : `pages/quizV1.html` et `pages/quizV2.html`, accessibles depuis la rubrique « Quiz ».
- **Constat** : les questionnaires proposaient déjà des réponses et des recommandations, mais l’utilisateur avait besoin d’un meilleur accompagnement pour comprendre les conseils, revenir sur ses choix et identifier les actions qu’il souhaitait essayer. Les résultats carbone historiques comportaient également des valeurs dont les hypothèses, les périodes ou les sources étaient insuffisamment documentées.
- **Objectif** : transformer les questionnaires en parcours de sensibilisation plus compréhensibles, avec des recommandations concrètes et un bilan utilisable après le quiz.

### Modifications réalisées

1. **Clarification du contenu** : révision des formulations et des tranches de réponse, conservation du rôle des explications, ajout de choix adaptés à certaines situations inconnues ou non applicables. Les deux questionnaires conservent leurs **11 et 21 questions**.
2. **Conseils adaptés aux réponses** : après validation, affichage de la réponse choisie, d’une explication et d’une action concrète à essayer. Les conseils sont accompagnés de références et de dates de consultation. Les liens ciblent des passages ou des pages pertinentes lorsque cela est possible.
3. **Navigation réversible** : retour à la question précédente, restauration des réponses et possibilité de les modifier. Une réponse modifiée doit être validée à nouveau avant de poursuivre.
4. **Bilan personnalisé** : présentation des réponses et des recommandations dans l’ordre du questionnaire, avec la possibilité de revoir ses réponses ou de recommencer.
5. **Plan d’action** : sélection des recommandations à l’aide de cases à cocher, compteur de sélection, affichage du plan et actualisation lorsque les choix changent. Le plan peut être imprimé ou enregistré en PDF depuis le navigateur.
6. **Résultat carbone historique mieux expliqué** : regroupement dans un volet du bilan, distinction entre résultat complet, résultat partiel et absence de résultat calculable. Les réponses sans coefficient sont indiquées avec un accès à leur modification.
7. **Corrections d’affichage et d’accessibilité** : respect de l’attribut `hidden`, séparation des vues du questionnaire et du bilan, gestion du focus et ajustements pour les petits écrans.
8. **Intégration des contributions de la classe** : lors des fusions, conservation des évolutions du menu et des liens vers le glossaire ajoutés en amont. Les définitions associées aux questions sont accessibles après validation.

### Sources et limites des informations

Les références des **conseils** sont affichées dans le parcours avec leur date de consultation. Elles comprennent notamment les recommandations de l’ADEME sur les usages numériques et le télétravail :

- [ADEME — Les bons gestes en télétravail](https://agirpourlatransition.ademe.fr/particuliers/agir-bureau/teletravailler/bons-gestes-teletravail) : streaming vidéo, messagerie et stockage en ligne.
- Les autres références et les passages associés sont indiqués dans les données des questions, dans `scriptsQuizV1.js` et `scriptsQuizV2.js`.

**Les sources des conseils ne valident pas automatiquement les coefficients carbone historiques.** Les incohérences et les pistes de correction de ces coefficients sont consignées dans [QUIZ-CARBONE.md](../../QUIZ-CARBONE.md).

Une réponse validée peut ne pas disposer de coefficient dans l’ancien barème. Elle est alors exclue de la somme, sans être remplacée par zéro et sans extrapolation. Un coefficient historique réellement égal à zéro reste pris en compte. Le bilan indique la couverture du calcul et les réponses exclues. Les équivalences éventuellement affichées portent sur la même somme historique.

Les unités, les périodes et les hypothèses de ce barème restent à vérifier. **Le résultat conservé est informatif et historique ; il ne doit pas être présenté comme une mesure validée de l’empreinte réelle de l’utilisateur.** Cette contribution améliore sa transparence, sans prétendre avoir établi une nouvelle méthode carbone.

### Choix d’écoconception appliqués

| N° | Choix | Application dans la contribution |
|---|---|---|
| 1 | Mutualiser le fonctionnement commun | Un moteur partagé, `quiz.js`, gère la navigation, les validations, le bilan et le plan pour les deux quiz. |
| 2 | Traiter les interactions dans le navigateur | La navigation et la constitution du plan ne nécessitent pas de service de calcul distant ajouté pour ces fonctionnalités. |
| 3 | Réutiliser les fonctions du navigateur | Impression et enregistrement en PDF via la fonction d’impression, sans moteur d’export PDF spécifique ajouté. |
| 4 | Réutiliser l’apparence du site | Conservation des couleurs et des composants existants ; styles communs aux quiz dans une feuille dédiée. |
| 5 | Favoriser un parcours utile et compréhensible | Possibilité de corriger ses réponses et de sélectionner seulement les actions adaptées à sa situation. |
| 6 | Faciliter la maintenance du contenu | Questions, explications, recommandations et références identifiables dans les données des questionnaires. |
| 7 | Prendre en compte différents usages | Navigation au clavier, focus visible et adaptation de l’affichage sur petit écran. |

La mutualisation facilite la maintenance ; elle ne suffit pas, à elle seule, à démontrer une réduction du poids transféré ou de la consommation énergétique.

### Bénéfices attendus

| Choix | Bénéfice attendu | Limite de l’évaluation |
|---|---|---|
| Conseils concrets et sourcés | Aider à comprendre les recommandations et à retrouver leur origine. | La modification effective des habitudes des utilisateurs n’a pas été mesurée. |
| Retour et modification des réponses | Permettre de corriger un choix sans recommencer tout le parcours. | Aucun gain de temps ou d’énergie n’a été quantifié. |
| Plan d’action sélectionnable et imprimable | Fournir une liste de gestes choisis par l’utilisateur, qu’il peut conserver. | Cocher une action ne prouve pas sa réalisation et ne modifie pas le calcul carbone. |
| Moteur commun aux deux quiz | Limiter les divergences de comportement et faciliter les corrections ultérieures. | Aucun gain chiffré de performance n’est revendiqué. |
| Résultat historique avec couverture explicite | Éviter de masquer les réponses sans coefficient et rendre visibles les limites du résultat. | Le barème historique reste à vérifier scientifiquement. |

Le bénéfice environnemental attendu est principalement **indirect et pédagogique** : mieux accompagner le choix d’actions pertinentes. Aucune réduction réelle d’émissions n’a été mesurée.

### Démarche et vérifications

La démarche a consisté à examiner les deux questionnaires, améliorer progressivement les parcours, tester les modifications, puis intégrer les évolutions de la branche de classe en résolvant les conflits.

| Vérification réalisée | Périmètre |
|---|---|
| Tests manuels | Parcours des quiz, lecture des conseils, navigation, sélection d’actions et vérification de l’affichage. |
| Tests automatisés dans Chrome headless | Parcours, navigation au clavier, modification des réponses, bilan, plan d’action, génération de PDF et contrôles sur petits écrans. |
| Tests WebKit via WKWebView sur macOS | Visibilité réelle des vues, relecture, redémarrage, liens du glossaire et résultats historiques complets, partiels, indisponibles ou égaux à zéro. |
| Vérification des liens locaux | Présence des fichiers et des ancres du glossaire concernés. |
| Contrôles du code | Syntaxe JavaScript et `git diff --check`. |

Le fichier [tests/quiz-visibility.html](../../tests/quiz-visibility.html) conserve des vérifications de régression. Les contrôles automatisés ont été réalisés avec l’aide de Codex ; les essais manuels ont complété ces vérifications.

**Limites** : les tests ne constituent pas un audit d’accessibilité complet. Ils ne démontrent pas non plus une économie d’énergie. Aucun bilan comparatif complet avant/après des requêtes, du poids transféré, du DOM, de Lighthouse ou de l’EcoIndex n’est établi dans cette documentation. Le maintien d’une classe EcoIndex A sur les pages modifiées n’est donc pas revendiqué.

### Répartition du travail

Travail individuel d’Aya MEZIANI : choix de l’amélioration, analyse du parcours, définition des comportements attendus, réalisation avec l’assistance de Codex, relecture des propositions, tests manuels et soumission des changements sur GitHub.

Les évolutions indépendantes apportées par les autres étudiants, notamment au menu et au glossaire, ont été conservées lors des fusions. Elles ne sont pas présentées comme des créations individuelles de cette contribution.

### Suggestions pour le site

**Améliorations immédiates**

1. Vérifier les sources, les unités et les périodes du barème carbone historique avant d’utiliser ses résultats comme une estimation environnementale fiable.
2. Compléter les essais d’accessibilité avec un lecteur d’écran et sur un téléphone physique.
3. Réaliser des mesures comparables avant/après sur les pages des quiz : cache vide, même navigateur, mêmes dimensions et mêmes étapes du parcours ; documenter le poids transféré, les requêtes, le DOM et l’EcoIndex.

**Extensions futures**

1. Remplacer le barème historique par une méthode documentée, avec des données traçables, un périmètre explicite et des hypothèses de calcul cohérentes.
2. Proposer une sauvegarde facultative du plan d’action pour retrouver ses choix lors d’une prochaine visite, en expliquant le stockage utilisé. Cette possibilité est distincte de l’enregistrement en PDF déjà disponible.

## Liste des fichiers créés ou modifiés

Les états ci-dessous décrivent les changements de cette contribution par rapport à sa version de départ.

| Fichier | État | Détail |
|---|---|---|
| `assets/scripts/scriptsQuizV1.js` | Modifié | Données, explications, recommandations et références du quiz 1. |
| `assets/scripts/scriptsQuizV2.js` | Modifié | Données, explications, recommandations et références du quiz 2. |
| `assets/scripts/quiz.js` | Créé | Moteur commun : navigation, validation, bilan, résultat historique et plan d’action. |
| `assets/styles/styleQuizv2.css` | Modifié | Ajustements d’affichage du quiz 2 et adaptation aux petits écrans. |
| `assets/styles/quiz.css` | Créé | Styles communs aux parcours, au bilan et à l’impression. |
| `pages/quizV1.html` | Modifié | Structure du quiz 1, bilan, plan et liens associés. |
| `pages/quizV2.html` | Modifié | Structure du quiz 2, accueil, bilan, plan et liens associés. |
| `QUIZ-CARBONE.md` | Créé | Relevé du barème historique, limites et propositions de correction. |
| `tests/quiz-visibility.html` | Créé | Vérifications de régression sur la visibilité et le fonctionnement des parcours. |
| `README.md` | Modifié | Présentation de la contribution et liens vers le relevé carbone et la pull request. |
| `docs/contributions/amelioration-quiz-aya-meziani.md` | À ajouter | Présente documentation de la contribution individuelle. |

## Dépôt GitHub

- **Branche de travail** : `feature/amelioration-quiz`.
- **Pull request** : [n° 49 — Améliorer les deux quiz et leurs conseils personnalisés](https://github.com/courdier/ecoconception/pull/49).
- **Intégration** : pull request fusionnée dans `courdier/ecoconception:M2Info_26-27`, au commit `4b80c6f`.
- **Repères dans l’historique** : `94e7e67` (premiers changements), `47a34e4` (refonte des deux parcours), `f0f7178` (README), `eef1560` (intégration des évolutions amont et du glossaire).
