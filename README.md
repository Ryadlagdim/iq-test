# Estimation du QI — test en cinq épreuves

Application web statique (HTML, CSS, JavaScript, sans build ni serveur) qui estime un QI à partir d'un test de 86 items répartis en cinq épreuves, avec un scoring de type test étalonné : difficulté par item, note standard par épreuve, QI de déviation et intervalle de confiance.

Trois langues : **français**, **anglais**, **arabe** (avec mise en page de droite à gauche).

> **Ce test n'est pas un test clinique.** Voir la section « Ce que ce test n'est pas ».

## Les cinq épreuves

| Épreuve | Items | Temps | Ce qu'elle mesure |
|---|---|---|---|
| Raisonnement fluide | 12 matrices 3×3 | 8 min | Détection de règles dans des figures, sans langage |
| Raisonnement verbal | 12 items | 5 min | Analogies et intrus |
| Raisonnement numérique | 12 items | 6 min | Suites logiques et petits problèmes |
| Mémoire de travail | empans adaptatifs | sans limite | Empans de chiffres en avant et en arrière |
| Vitesse de traitement | série chronométrée | 60 s | Appariement symbole → chiffre |

Les items de chaque épreuve sont ordonnés du plus facile au plus difficile. Les épreuves chronométrées ont une limite réelle : à l'expiration, les items non traités comptent comme faux, comme dans un test de groupe.

## Comment le score est calculé

1. **Difficulté par item.** Chaque item porte une difficulté sur une échelle logistique (logits), fixée a priori à la conception de l'item.
2. **Aptitude par épreuve.** Les réponses sont traitées par un modèle logistique à deux paramètres (2PL). L'aptitude est la moyenne a posteriori (EAP) calculée sur une grille de −4 à +4 logits avec un a priori normal standard. L'écart-type de la loi a posteriori fournit l'erreur standard conditionnelle de l'épreuve — c'est de là que vient l'intervalle de confiance, au lieu d'un chiffre unique.
3. **Notes standard.** Note standard = 10 + 3 × aptitude (moyenne 10, écart-type 3) pour chaque épreuve.
4. **Composite.** QI = 100 + 15 × z, où z est la moyenne pondérée des cinq aptitudes, standardisée. Pondérations : fluide 0,30 ; verbal 0,25 ; numérique 0,20 ; mémoire 0,15 ; vitesse 0,10. La corrélation entre épreuves est supposée à 0,60 pour calculer la dispersion du composite et son erreur.
5. **Intervalle de confiance.** L'erreur standard du QI combine celles des épreuves ; l'intervalle affiché est à 90 % (±1,645 erreur standard).
6. **Âge.** L'âge saisi ajuste les normes par une courbe de développement provisoire : le score attendu monte jusqu'à environ 20 ans, puis décline lentement, plus tôt pour la vitesse de traitement que pour le raisonnement verbal.
7. **Vitesse de traitement.** Cette épreuve est calibrée sur le nombre de réponses justes en 60 s (moyenne a priori 24, écart-type 6,5), pas par le modèle 2PL : un test de vitesse se modélise mal par des items dichotomiques sans temps de réponse.

## Les trois langues

Les épreuves non verbales (matrices, suites, empan, vitesse) partagent un même jeu d'items ; seules les consignes sont traduites.

**Les items verbaux ne sont pas traduits.** Chaque langue a son propre jeu de 12 items, écrit directement dans cette langue : une analogie valide en français peut être vide de sens ou piégeuse en arabe. Les items occupent les mêmes positions de difficulté dans les trois langues (même valeur a priori par emplacement), ce qui vise une équivalence de difficulté — **équivalence visée, non mesurée** : aucune étude d'équivalence inter-langues n'a été menée.

L'arabe est rendu de droite à gauche : direction du document, ordre des options, lettres de réponse (أ ب ج د) et isolation des nombres pour que les suites numériques ne se réordonnent pas.

## Ce que ce test n'est pas

- Aucun échantillon normatif n'a été constitué. Il n'y a pas de tables normatives par âge issues de données réelles.
- Les difficultés des items sont fixées a priori ; elles n'ont pas été estimées sur des réponses réelles.
- Aucune fidélité (test-retest, cohérence interne) n'a été mesurée.
- La corrélation inter-épreuves utilisée pour le composite est une hypothèse (0,60), pas une estimation.
- Le test est auto-administré, sans surveillance : rien n'empêche de chercher les réponses, de prendre plus de temps ou d'utiliser une calculatrice.
- Aucune validation clinique. Ce n'est pas un diagnostic et cela ne remplace pas un bilan par un psychologue.

Ce qui reste honnête : la structure du test, la progression de difficulté, le traitement statistique des réponses et l'intervalle de confiance sont construits comme dans un instrument réel. Le chiffre affiché est une estimation avec une marge d'erreur, pas une mesure exacte.

## Vie privée

Tout tourne dans le navigateur. Aucune requête réseau, aucun compte, aucun serveur. Les résultats sont enregistrés dans le `localStorage` de l'appareil (30 derniers) et effaçables depuis l'écran « Historique ».

## Technique

Un seul fichier `index.html`, sans dépendance ni étape de build. Le rendu des matrices est généré en SVG à partir de règles d'attributs ; les distracteurs sont la bonne réponse avec exactement un attribut cassé, ce qui garantit qu'ils sont faux sans ambiguïté.

Pour lancer en local : ouvrir `index.html`, ou `python3 -m http.server` dans le dossier.
