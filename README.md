# e-Schato — corpus

Éditions TEI des textes du projet [e-Schato: Eschatologie dans les textes du XVIe siècle](https://e-schato.github.io).

- `tei/` : une TEI par texte, nommée d'après son identifiant : `ustc-<n°>` (notice de l'Universal Short Title
  Catalogue) ou `eschato-<n°>` pour un texte sans numéro USTC connu au moment de sa publication ; si l'on en trouve un ensuite,
  il est ajouté dans l'en-tête, et l'identifiant ne change pas.
- `catalogue.csv` : liste des textes, produite à partir des en-têtes TEI : titre, année (`annee_restituee` : « oui » quand la page
  de titre ne l'imprime pas), lieu, langues de l'imprimé (`frm` français du XVIe siècle, `la` latin,
  `grc` grec, `es` espagnol ; une langue n'est notée que si un passage entier l'emploie), numéro USTC, exemplaire.

Le texte est découpé en segments `<seg>`, chacun sous deux formes : diplomatique (`<orig>`, avec fins de ligne et
sauts de page) et normalisée (`<reg>`). Une normalisation tranchée par une personne porte `@resp="#relecture-norm"` ; sans cet
attribut, elle vient des outils décrits dans l'en-tête (`<appInfo>`).
Un résumé de quelques lignes figure dans l'en-tête (`<profileDesc>/<abstract>`) : il est écrit par un outil (`<appInfo>`), et porte `@resp` seulement quand une personne l'a relu.
`@cert="low"` signale une normalisation automatique incertaine. Les sauts de page (`<pb>`) renvoient aux images
IIIF de la bibliothèque qui conserve l'exemplaire.
Dans la description de l'édition (`<sourceDesc>`), `<supplied reason="absent-page-de-titre">` entoure la date ou l'auteur que la page de titre n'imprime pas ; on les
cite entre crochets : [1589], [Touchard, Jean].

Les références à la Bible, dans le texte ou en marge, sont balisées dans `<orig>` : `<ref type="bible" cRef="Is 42">Eſaie 42.</ref>`.
`@cRef` donne le livre, le chapitre et, si l'imprimé le dit, le verset (`1Co 6,15`) ; l'en-tête (`<refsDecl>`) explique les sigles et la
numérotation. `//ref[@cRef]` les compte toutes : une référence partagée entre deux segments est en deux balises, dont la première seule
porte `@cRef`. Le balisage est automatique ; une référence dont le livre reste incertain n'est pas balisée.

Licence : [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.fr).
Manière de citer : à compléter.
