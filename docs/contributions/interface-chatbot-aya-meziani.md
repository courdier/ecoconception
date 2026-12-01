# Interface du chatbot — Aya MEZIANI

## Groupe

Aya MEZIANI, Teddy GREZE et Fanirininony ANDRIATOMBONTSOA.

Je présente ici ce que j’ai fait dans le projet.

## Langage

JavaScript, HTML et CSS, sans bibliothèque.

## Ma mission — L’interface du chatbot

Mon objectif était un chatbot utilisable depuis n’importe quelle page du site, simple à ouvrir et à comprendre.

| Partie de l’interface | Ce qu’elle fait |
| --- | --- |
| Bouton « Une question ? » | Ouvre le chatbot, qui n’est téléchargé qu’à ce moment. |
| Première ouverture | Propose de découvrir l’atelier ou d’accéder au chatbot, puis mémorise le choix. |
| Zone de conversation | Affiche les questions et les réponses, gardées d’une page à l’autre. |
| Suggestions | Sujets liés à la page consultée et « Pour aller plus loin ». |
| Lien vers l’atelier | Explique comment le chatbot a été conçu. |

## Règles d’écoconception que j’ai appliquées

| Règle | Application | Bénéfice attendu |
| --- | --- | --- |
| Guider le visiteur | Suggestions et invitation vers l’atelier. | Moins de questions mal comprises, donc moins de relances. |
| Garder des échanges courts | Quelques phrases et un lien vers la page complète. | Moins de contenu à afficher. |
| Préparer une réponse une fois et la servir à tous | L’interface affiche des réponses déjà prêtes. | Aucune génération à chaque question. |
| Rester léger | Aucune bibliothèque, icônes dessinées en SVG. | Rien d’inutile à télécharger. |

## Tests au clavier et sur petit écran

- Au clavier, le focus arrive sur le bon élément à l’ouverture et la touche Échap ferme le panneau.
- Les réponses sont annoncées aux lecteurs d’écran.
- Sur petit écran, le bouton devient une icône et le panneau occupe l’écran sans défilement horizontal.

## Suggestions

- **Immédiat** — Faire essayer l’interface à quelques personnes sur leur téléphone et noter ce qui les gêne.
- **Plus tard** — Tester avec un vrai lecteur d’écran et permettre de revoir l’invitation à la demande.

## Fichiers liés à ma mission

| Fichier | Rôle |
| --- | --- |
| `assets/scripts/chatbot-eco.js` (modifié) | Interface, conversation et invitation. |
| `assets/styles/chatbot-eco.css` (modifié) | Apparence du chatbot et de l’invitation. |

## Dépôt sur GitHub

La première version a été déposée en un commit commun signé par les trois membres ([PR n° 50](https://github.com/courdier/ecoconception/pull/50)). J’ai ensuite déposé mon complément avec mon propre compte ([PR n° 53](https://github.com/courdier/ecoconception/pull/53)).
