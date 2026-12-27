# Layering parfums

Appli qui dit si deux parfums de la collection se superposent, par lequel commencer et combien de pschitts mettre.

Page statique : `index.html` contient toute l'appli, sans serveur ni compte.

## La collection

Elle se trouve dans `collection.json`. Un parfum ressemble à ceci :

```json
"jabal-al-toubad": {
  "nom": "Jabal Al Toubad", "maison": "Arabian Oud", "conc": "Eau de parfum",
  "fam": ["ambré", "floral", "boisé"],
  "tete": ["encens", "bergamote"], "coeur": ["jasmin"], "fond": ["patchouli", "vanille"],
  "jus": "#b8552e", "poids": null
}
```

- `fam` : une à trois familles, la dominante d'abord, parmi agrume, aromatique, vert, aquatique, fruité, floral, poudré, épicé, boisé, ambré, gourmand, musqué, cuir, oud, encens.
- `jus` : la couleur affichée dans le flacon.
- `poids` : `null` pour le laisser calculer d'après les notes, ou un nombre de 1 (léger) à 10 (lourd).
- `maj`, en haut du fichier : la date affichée dans l'appli.

Les parfums ajoutés et les duos gardés dans l'appli restent sur l'appareil de la personne qui l'utilise.

## Crédits

Règles inspirées des guides de layering de [Scentbird](https://www.scentbird.com/blog/how-to-layer-fragrances/) et de [Byrdie](https://www.aol.com/articles/layer-perfumes-create-own-signature-173427342.html). Police Ysabeau Office, licence SIL OFL 1.1 (`polices/OFL.txt`).
