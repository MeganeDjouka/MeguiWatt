# Charte du projet — MeguiWatt

Autrice : Megui · Version 1 · 9 décembre 2026

## 1. Problème et idée

Les personnes qui utilisent chaque jour de l'électricité pour des usages flexibles (recharge de voiture, lave-linge, chauffe-eau) ne savent pas à quel moment elle est la moins carbonée. Quand beaucoup de monde consomme en même temps, la demande dépasse ce que les sources bas carbone peuvent fournir et le réseau fait appel à des centrales plus émettrices de CO2.

L'idée : prévoir les moments où l'électricité est la plus propre, pour que chacun puisse y décaler ses usages flexibles.

## 2. Ce que je veux apprendre

À la fin du projet, je sais bien appliquer les six compétences d'une data scientist :

1. Collecter, nettoyer et explorer des données réelles.
2. Évaluer rigoureusement un modèle (découpage temporel, méthodes de référence).
3. Entraîner et comparer des modèles (références, modèles classiques, deep learning).
4. Quantifier l'incertitude d'une prévision.
5. Transformer une prévision en décision.
6. Mettre en production et communiquer (API, interface, documentation, posts).

## 3. Réussite

Je considère le projet comme réussi si je peux répondre OUI à ces cinq questions.

**1. Mon modèle est-il meilleur que deux méthodes simples ?**
- Test : je mets de côté plusieurs mois de données que le modèle n'a jamais vues. Mon erreur moyenne y est plus petite que celle de « la valeur d'hier à la même heure » et de « la valeur de la semaine dernière à la même heure ».
- Preuve : un tableau qui compare les trois erreurs.

**2. Mes intervalles d'incertitude sont-ils fiables ?**
- Test : quand l'outil annonce une fourchette à 80 %, la vraie valeur tombe dedans entre 75 % et 85 % du temps, sur les mêmes données mises de côté.
- Preuve : un graphique de vérification.

**3. Une personne extérieure peut-elle utiliser la démo ?**
- Test : je demande à 3 personnes qui ne connaissent pas le projet d'obtenir un créneau. Au moins 2 sur 3 y arrivent en moins de 2 minutes, sans aide.
- Preuve : mes notes de test, et le lien de la démo.

**4. Une personne extérieure peut-elle relancer le projet ?**
- Test : quelqu'un clone le dépôt et le lance en suivant uniquement le README, en moins de 15 minutes.
- Preuve : son retour, et le README.

**5. Le projet a-t-il été mené jusqu'au bout et suivi publiquement ?**
- Test : chacune des 8 étapes se termine par une release (une version numérotée du projet, publiée sur GitHub, de v0.1.0 à v1.2.0). J'ai publié mes 8 posts, et au moins 3 d'entre eux ont reçu un commentaire ou un message d'une personne du métier (data, énergie).
- Preuve : la page « Releases » du dépôt, et les posts.

## 4. Mes valeurs

| Valeur | Comment ça se voit |
|---|---|
| Rigueur | Évaluation honnête, résultats reproductibles, limites écrites et mesurées (simulation de l'effet du grand nombre). |
| Envie d'évoluer | Un post par étape, une rétrospective à la fin de chaque étape. |
| Courage | Dépôt public dès le début, erreurs montrées, sujets nouveaux abordés. |

## 5. Limites

- Les prévisions sont informatives, pas un conseil professionnel.
- Le gain d'un foyer seul est modeste ; l'effet vient du grand nombre.
- Le chiffre de CO2 est une estimation liée à la production en France.
- Je ne peux pas mesurer l'effet réel de mes conseils à grande échelle : je le simule, sans pouvoir le vérifier dans la réalité.
