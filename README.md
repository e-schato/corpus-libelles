# e-schato — corpus des libelles

Éditions TEI des libelles du projet e-schato (eschatologie et présence de l'Apocalypse dans les textes du XVIe siècle).

- `tei/` : une TEI par texte, nommée d'après son identifiant : `ustc-<n°>` (notice de l'Universal Short Title
  Catalogue) ou `eschato-<n°>` pour un texte absent de l'USTC. Un identifiant ne change jamais.
- `catalogue.csv` : liste des textes, produite à partir des en-têtes TEI.

Le texte est découpé en segments `<seg>`, chacun sous deux formes : diplomatique (`<orig>`, avec fins de ligne et
sauts de page) et normalisée (`<reg>`). Une normalisation relue à la main porte `@resp="#relecture-norm"` ;
`@cert="low"` signale une normalisation automatique incertaine. Les sauts de page (`<pb>`) renvoient aux images
IIIF de la bibliothèque qui conserve l'exemplaire.

Licence : [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.fr).
Manière de citer : à compléter.
