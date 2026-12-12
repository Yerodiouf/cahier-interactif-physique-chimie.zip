# Cahier interactif de physique-chimie

Des activités interactives de physique-chimie pour le collège et le lycée, conçues comme une **ressource TICE** (technologies de l'information et de la communication pour l'enseignement) qui fonctionne **sans connexion Internet**, sans compte et sans serveur.

Le projet part d'un constat issu de mon travail de master sur l'apport de l'intelligence artificielle et du numérique dans l'enseignement de la physique-chimie au Sénégal : un outil n'a d'intérêt que s'il est accessible dans les conditions réelles des classes (connexion limitée, matériel varié) et s'il s'appuie sur une démarche pédagogique claire.

![Loi d'Ohm, mode explorer](docs/captures/ohm-explorer.png)

## Ce que contient le projet

| Activité | Ce que l'élève fait | Notion travaillée |
|---|---|---|
| **Loi d'Ohm, explorer** | Fait varier R et U, observe I et la droite U = f(I) | Proportionnalité entre U et I, rôle de R |
| **Loi d'Ohm, défi** | Relève au moins trois mesures (avec une incertitude simulée de ±2 %) pour retrouver une résistance cachée | Modélisation, lecture d'un coefficient directeur, unités (mA, kΩ) |
| **Dilution, explorer** | Choisit C0, la fiole et V0, voit C et le facteur de dilution | Conservation de la quantité de matière, C0·V0 = C·V |
| **Dilution, défi** | Calcule le volume de solution mère à prélever | Application de la relation, protocole |
| **Quiz** | Répond à 8 questions tirées au hasard, avec correction expliquée | Révision (électricité, solutions, acides et bases, matière) |
| **Mon bilan** | Consulte ses résultats et les exporte en CSV | Suivi de la progression |

### Retours pédagogiques ciblés
Le logiciel ne se contente pas de dire « faux ». Il repère des erreurs fréquentes et le dit :
- en Ohm, si la valeur proposée correspond à la pente lue en kΩ, il signale un **problème d'unité** (I est en mA sur le graphique) ;
- en dilution, il distingue la confusion entre **facteur de dilution** et volume, et entre **volume de solution mère** et volume d'eau à ajouter.

## Choix de conception

- **Hors ligne** : HTML, CSS et JavaScript simples, aucune bibliothèque externe, aucune police web. Le site s'ouvre en double-cliquant sur `index.html`.
- **Léger** : quelques dizaines de ko, utilisable sur un ordinateur ancien ou un téléphone d'entrée de gamme.
- **Respect des données** : les résultats restent dans le navigateur de l'élève (`localStorage`). Rien n'est envoyé sur Internet. L'élève peut exporter ou effacer ses données.
- **Accessible** : navigation au clavier, étiquettes de formulaire, zones à annonce vocale (`aria-live`), contrastes suffisants, mouvement réduit respecté.
- **Calculs testés** : la logique de physique-chimie est séparée de l'interface (`js/logic.js`) et couverte par des tests automatiques.

## Utiliser le projet

**En local** : télécharger le dépôt, puis ouvrir `index.html` dans un navigateur.

**En ligne avec GitHub Pages** : dans le dépôt, *Settings → Pages*, choisir la branche `main` et le dossier `/ (root)`, puis enregistrer. Le site est publié à l'adresse `https://<ton-compte>.github.io/<nom-du-depot>/`.

**Tests** :
```bash
npm test
```

## Structure

```
index.html          page unique, quatre sections
css/style.css       mise en forme (feuille à carreaux)
js/logic.js         calculs (loi d'Ohm, dilution), testés
js/data.js          banque de questions du quiz
js/store.js         enregistrement local et export CSV
js/graph.js         tracé des graphiques sur <canvas>
js/ohm.js           activité loi d'Ohm
js/dilution.js      activité dilution
js/quiz.js          quiz
js/app.js           navigation et bilan
tests/              tests des calculs
docs/               fiche pédagogique et captures
```

## Limites et suite du projet

- Ce projet est un **prototype** : il n'a pas encore été expérimenté en classe. Les retours d'enseignants et d'élèves sont la prochaine étape.
- Le contenu couvre trois thèmes. Il est facile d'ajouter des questions dans `js/data.js` ou de nouvelles activités sur le même modèle.
- Pistes de recherche envisagées : analyser quelles erreurs sont les plus fréquentes, concevoir une séquence où l'élève utilise l'outil avec et sans retour détaillé, et étudier ce que peut apporter un assistant d'IA pour formuler des retours personnalisés, en vérifiant sa fiabilité et son accessibilité en contexte de ressources limitées.

Voir la [fiche pédagogique](docs/FICHE_PEDAGOGIQUE.md) pour l'utilisation en classe.

## Auteur

Yéro Ndiaye Diouf, titulaire d'un Master 2 Physique-Chimie option Enseignement (UCAD, Dakar), développeur web et bases de données.

## Licence

MIT, voir [LICENSE](LICENSE).
