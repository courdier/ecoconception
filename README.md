# Éco-Conception de Services Numériques

Bienvenue sur le site pédagogique en éco-conception de services numériques ! Ce site a pour objectif de sensibiliser les développeurs, les étudiants, et les professionnels aux bonnes pratiques de développement durable dans le domaine du numérique. Il propose des ressources, des travaux pratiques (TP), et des outils pour aider à réduire l'empreinte écologique des services numériques.

## Table des matières

- [À propos](#à-propos)
- [Structure du site](#structure-du-site)
- [Technologies utilisées](#technologies-utilisées)
- [Utilisation](#utilisation)
- [Contributions](#contributions)

## À propos

Ce site a été développé dans le cadre de mon stage de recherche en éco-conception de services numériques, en collaboration avec COURDIER Remy, enseignant à l'Université de La Réunion et l'École d'Ingénieurs de Saint-Pierre, où je suis actuellement étudiante en informatique. L'objectif est de fournir une plateforme éducative pour sensibiliser les étudiants, les enseignants, et les professionnels à l'importance de réduire l'impact environnemental des services numériques.

## Structure du site

- **Accueil** : Introduction à l'éco-conception, ses enjeux, et son importance dans le développement de services numériques.
- **Ressources** : Liens vers des articles, livres, et outils pour approfondir vos connaissances.
- **Quelques chiffres** : Infographies illustrant l'empreinte numérique des principaux services (ChatGPT, Netflix, Gmail).
- **Quiz** : le site comprends 3 quiz interactifs pour comprendre l'impact de nos usages quotidiens des services numériques. La méthode de calcul du résultat carbone et ses limites utilisé dans un des quiz sont détaillées dans [QUIZ-CARBONE.md](./QUIZ-CARBONE.md). Paris ces 3v quiz, il y a également un quiz spécialisé sur le sujet de la génération d'images par IA.
- **Travaux Pratiques (TP)** : Des exercices pratiques pour mettre en œuvre les principes d'éco-conception dans des projets concrets.
  - **TP 01** : Introduction à SonarQube et Eco Code
  - **TP 02** : Optimisation des Ressources Web
  - **TP 03** : Détection et Réduction des Scripts Inutilisés
  - **TP 04** : Optimisation de l'Utilisation des Polices Web
  - **TP 05** : [Optimiser du code](./pages/en-pratique/tp05.html) dans sept langages et comparer les opérations et les copies.
  - **Atelier interactif IA** : Génération d’images par IA : à quel coût ?
- **Outils** : Présentation des outils recommandés pour l'analyse et l'optimisation écologique des services numériques.
- **Terminologie** : Définitions des termes clés de l'éco-conception, classées en quatre thèmes.

## Technologies utilisées

- **HTML5** : Pour structurer le contenu.
- **CSS3** : Pour le style et la mise en page.
- **JavaScript** : Pour les fonctionnalités interactives.
- **SonarQube** : Pour l'analyse de la qualité du code et de l'éco-conception.
- **Lighthouse** : Pour l'évaluation des performances web.
- **GitHub Pages** : Pour l'hébergement du site.

## Utilisation

Ce site est conçu à des fins pédagogiques pour soutenir l'enseignement de l'éco-conception numérique. Il peut être utilisé par des étudiants, des enseignants, et des professionnels souhaitant approfondir leurs connaissances sur les bonnes pratiques de développement durable dans le numérique.

### Comprendre la page avec le chatbot

Ouvrez **Une question ?**, puis **Comprendre cette page** pour retrouver trois réponses courtes et des liens vers les sections utiles. **Retour à la conversation** permet de reprendre le fil. Chaque page contient sa propre aide, sans requête supplémentaire.

L’aide couvre les neuf rubriques du menu (**Home**, **Quiz**, **Chiffres**, **Outils**, **Langages**, **Ateliers**, **Ressources**, **Débat** et **Terminologie**), ainsi que la [fiche Netflix](./pages/fiches/netflix.html) et l’[atelier ChatBot éco-conçu](./pages/en-pratique/atelier-chatbot.html).

## Contributions

Référez vous a la documentation, pour contribuer de manière efficiente. [Contribution projet : Eco-conception](./CONTRIBUTION.MD)

Les contributions sont les bienvenues pour améliorer ce projet et enrichir son contenu. Si vous souhaitez contribuer :

1. **Fork** le projet depuis GitHub.
2. Créez une nouvelle branche pour votre fonctionnalité (`git checkout -b feature/NouvelleFonctionnalite`).
3. Effectuez vos modifications et validez-les (`git commit -m 'Ajouter une nouvelle fonctionnalité'`).
4. Poussez vos modifications sur GitHub (`git push origin feature/NouvelleFonctionnalite`).
5. Ouvrez une pull request pour soumettre vos changements.

### Amélioration des quiz — Aya MEZIANI

- Les quiz 1 et 2 proposent des conseils adaptés aux réponses, avec des sources et leurs dates de consultation.
- La navigation permet de revenir aux questions précédentes, de retrouver les réponses validées et de les modifier.
- Le bilan permet de sélectionner des conseils pour créer un plan d’action imprimable ou enregistrable en PDF.
- Le résultat carbone historique peut être partiel lorsque certaines réponses sont sans coefficient. Sa méthode et ses limites sont détaillées dans [QUIZ-CARBONE.md](./QUIZ-CARBONE.md).

[Pull request n° 49](https://github.com/courdier/ecoconception/pull/49)

### Page « Chiffres » : données globales et liens — Abdoul Fatao OUEDRAOGO

- Chiffres mondiaux et français sourcés (ADEME, Arcep), section « À retenir » avec un lien vers le simulateur et lien du cours vers la page Ressources.
- Documentation : [docs/contributions/chiffres-donnees-globales.md](./docs/contributions/chiffres-donnees-globales.md)

[Pull request n° 43](https://github.com/courdier/ecoconception/pull/43) · [Pull request n° 54](https://github.com/courdier/ecoconception/pull/54)

### Simulateur d'empreinte CO₂ des équipements — Abdoul Fatao OUEDRAOGO et Yanis VINGADASSAMY

- Nouvelle page qui calcule l'empreinte annuelle de ses appareils et le gain obtenu en les gardant plus longtemps.
- Documentation : [docs/contributions/simulateur-equipements.md](./docs/contributions/simulateur-equipements.md)

[Pull request n° 46](https://github.com/courdier/ecoconception/pull/46)

### Chatbot écoconçu et atelier interactif

**Membres du groupe** — Teddy GREZE, Aya MEZIANI et Fanirininony ANDRIATOMBONTSOA.

- Le chatbot se charge à la demande et propose, à la première ouverture, de découvrir l’atelier ou de commencer la conversation.
- Dans le navigateur, il applique des règles de calcul ou reconnaît le sujet pour afficher une réponse préparée. En cas d’hésitation, il peut demander une précision ou proposer un extrait du site.
- L’atelier permet d’essayer le chatbot, d’explorer l’effet du seuil de confiance sur les résultats des tests et de visualiser la compression du modèle.

[Documentation du projet de groupe](./docs/contributions/chatbot-eco-concu.md)

### Interface du chatbot — Aya MEZIANI

- Participation à la réalisation de l’interface commune, avec le bouton « Une question ? », le panneau de conversation et l’affichage des suggestions.
- Ajout d’une invitation à la première ouverture du chatbot pour découvrir l’atelier ou accéder directement à la conversation.
- Mémorisation du choix dans le navigateur, gestion du focus clavier et ajustement du contraste du bouton « Découvrir l’atelier ».

[Documentation de la contribution](./docs/contributions/interface-chatbot-aya-meziani.md) · [Pull request n° 53](https://github.com/courdier/ecoconception/pull/53)

## Licence

Ce projet est sous licence MIT. Consultez le fichier [LICENSE](LICENSE) pour plus de détails.
