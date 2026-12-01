# Tout changement visuel passe d'abord par l'outil de design (Claude Design)

## Règle

- Une demande qui crée un **écran**, un **état**, un **élément visible** (bouton, carte, ligne, interrupteur, widget, icône) ou qui **change l'apparence** d'un écran existant **n'est pas codée** tant que l'outil de design (Claude Design) ne l'a pas maquettée.
- À la place, on prépare tout de suite un **prompt pour l'outil de design**, à copier tel quel par l'utilisateur :
  1. le contexte en deux lignes (projet, direction visuelle à garder) ;
  2. pour chaque demande : l'écran concerné (identifiant de maquette), ce qui existe aujourd'hui, ce que l'utilisateur veut (ses mots, précisés), le comportement, les états (vide, normal, erreur, nuit…), les textes proposés, les animations, ce qui est **facultatif ou volontaire** ;
  3. les contraintes déjà connues : règles produit, valeurs, accessibilité, décisions passées ;
  4. ce qu'on attend en retour : écrans en version normale, texte agrandi et animations réduites, notes d'animation, cas limites.
- Le prompt reprend **les informations déjà présentes** (maquettes, journal des écarts, mémoire, décisions de la conversation) ; il ne pose à l'utilisateur que les questions vraiment ouvertes, à la fin.
- **Un seul endroit : le journal des écarts aux maquettes** (règle `5-journal-ecarts-maquettes`). Chaque nouvelle demande visuelle y devient une **section numérotée « — à maquetter »** ; chaque écart à une maquette existante, une **ligne datée** du tableau. Le journal porte en tête la **date de la dernière livraison de maquettes intégrée**.
- Le prompt à copier se tire de ce journal (idéalement par un petit script du projet) : sections « à maquetter » / « à reporter » + lignes datées depuis la dernière livraison. Il est donné dans la réponse, ou en fichier ouvert pour l'utilisateur s'il est long.
- Quand les maquettes reviennent et sont intégrées : mettre à jour la date de livraison, retirer les lignes et sections devenues la maquette.
- Le lot de code part **quand la maquette revient** ; il suit la maquette et consigne tout écart dans le journal.

## Ce qui n'est pas visé

- Le comportement sans changement visible (logique, calcul, données, texte d'une notification, routage, raccourcis système, performance).
- La reprise d'un élément déjà maquetté ailleurs, à l'identique.
- Une correction qui ramène l'app vers la maquette.

## Pourquoi

Les maquettes font foi : un écran inventé dans le code devient un écart à rattraper. Passer d'abord par l'outil de design garde l'app et les maquettes alignées, et un seul journal évite de perdre des demandes entre deux livraisons.
