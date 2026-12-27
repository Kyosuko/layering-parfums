# Layering parfums

Appli qui dit si deux parfums de la collection matchent, avec un score expliqué, par lequel commencer et combien de pschitts mettre.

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

## Le verdict

Chaque duo part de 50 points. L'appli affiche chaque ligne du calcul.

| Critère | Points |
| --- | --- |
| Familles principales, de « se gênent » à « se complètent » | −18 à +18 |
| Autres facettes | −12 à +12 |
| Notes en commun, hors notes très volatiles | +4 chacune, 12 au plus |
| Écart de poids | 0 à +6 |
| Deux parfums intenses ensemble | en moins, 69 au plus s'ils sont tous les deux lourds |
| 18 notes différentes ou plus | −5 |

À partir de 70, ça matche. De 50 à 69, à petite dose. En dessous de 50, ça ne matche pas.

Le poids d'un parfum, sur 10, est la moyenne de ses notes, de 2 (citron, menthe) à 10 (vanille, oud, cuir). Le fond compte pour 65 %, le cœur pour 25 % et la tête pour 10 %. La concentration l'ajuste ensuite, de −20 % pour une eau de Cologne à +15 % pour un extrait. Le plus lourd passe en premier.

Ce sont des repères, pas des mesures.

## La météo

Avec une ville ou une position, l'appli lit la météo du moment sur [Open-Meteo](https://open-meteo.com/), ou sur [MET Norway](https://api.met.no/) si le premier ne répond pas, et note de 0 à 5 si chaque parfum, et le duo, vont avec la température ressentie.

Chaque parfum a une température idéale : moitié d'après ses familles (agrume 28 °C, floral 20 °C, boisé 13 °C, ambré 7 °C…), moitié d'après son poids. Jusqu'à 3 °C d'écart, il a 5 sur 5. Au-delà, la note baisse, plus vite s'il fait trop chaud que s'il fait trop froid.

Le score global compte 70 % de layering et 30 % de météo. Il reste dans la zone du moins bon des deux, donc il n'est vert que si les deux sont verts.

La position est arrondie à une dizaine de kilomètres avant d'être envoyée au service météo. L'appli la garde seulement sur l'appareil.

## Les notes des parfums ajoutés

L'appli cherche les notes toute seule quand un parfum est ajouté, importé ou choisi pour un duo :

1. dans `catalogue.txt`, une liste de classiques : une ligne par parfum, `nom|marque|concentration|familles|tête|cœur|fond` ;
2. dans deux bases ouvertes, l'[API de Scento](https://www.scento.com/fr/developers/api-parfum) et le [10ML Fragrance Index](https://10ml.com/perfume-api), et garde la fiche la plus complète pour la bonne concentration ;
3. dans [Perfume Picks](https://perfumepicks.app/), en dernier recours : ses fiches sont parfois fausses, l'appli les marque « à vérifier » ;
4. à défaut, elle devine les familles d'après le nom et la marque, et affiche le verdict comme une estimation.

Une fiche trouvée est gardée sur l'appareil. Un parfum introuvable est cherché de nouveau au bout de 30 jours.

### Fragrantica, Parfumo et les autres sites

Fragrantica et Parfumo n'autorisent pas les lectures automatiques. L'appli ouvre donc la page du parfum, la personne fait une capture d'écran ou copie le texte, et l'appli lit les notes et les range sur ce parfum.

La lecture des captures se fait sur l'appareil avec [Tesseract.js](https://github.com/naptha/tesseract.js) (dossier `lecture/`, environ 5 Mo, chargé seulement à la première capture). Aucune image n'est envoyée.

## Crédits

Data: [10ML Fragrance Index](https://10ml.com/perfume-api). Notes : [Scento](https://www.scento.com/fr/developers/api-parfum) et Perfume Picks (perfumepicks.app). Météo : [Open-Meteo](https://open-meteo.com/) et [MET Norway](https://api.met.no/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr), températures arrondies et ressenti calculé. Lecture de texte : Tesseract.js et Tesseract, licence Apache 2.0 (`lecture/LICENSE-tesseract.txt`).

Règles inspirées des guides de layering de [Scentbird](https://www.scentbird.com/blog/how-to-layer-fragrances/) et de [la parfumeuse Pia Long](https://www.aol.com/articles/layer-perfumes-create-own-signature-173427342.html). Police Ysabeau Office, licence SIL OFL 1.1 (`polices/OFL.txt`).
