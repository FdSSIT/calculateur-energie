# Calculateur de prix moyen de l'énergie – Bruxelles

Outil public de consultation des prix moyens de l'électricité, du gaz et du mazout
à Bruxelles (source CREG), destiné aux services d'aide aux personnes.
Bilingue FR / NL. Conçu pour être intégré en iframe dans une page du site.

## Contenu du dépôt

Les prix vivent dans un **dépôt séparé**, `calculateur-energie-donnees`, pour que la
personne qui encode puisse les mettre à jour sans avoir accès au code de l'outil.
Les deux dépôts sont servis par la même adresse, donc le calculateur lit son voisin
sans aucune configuration réseau.

| Fichier | Rôle |
|---|---|
| `index.html` | Le calculateur public. C'est la page que l'iframe charge. |
| `fonts/` | La police Oxygen (SIL Open Font License), servie depuis ce dépôt. |
| `encodage/index.html` | Page d'encodage, à adresse séparée. Lit le classeur Excel et produit `donnees.json`. |
| `encodage/vendor/xlsx-lite.js` | Lecteur/écrivain de fichiers Excel écrit pour ce projet, sans dépendance. |

Dans le dépôt `calculateur-energie-donnees` : `donnees.json` (les prix lus par
l'outil) et `Modele-donnees-energie.xlsx` (le classeur de travail).

## Ce que les pages font — et ne font pas

- **Aucun appel réseau sortant.** Pas de CDN, pas de police distante, pas de mesure
  d'audience, pas de bibliothèque tierce. La police est servie depuis ce dépôt,
  précisément pour éviter d'envoyer l'adresse IP des visiteurs à un service externe.
- **Aucun cookie.** Le seul élément conservé dans le navigateur est la langue choisie.
- **Aucune donnée à caractère personnel.** L'outil ne manipule que des prix publics
  et des nombres saisis à l'écran, qui ne quittent pas le navigateur.
- La page d'encodage lit le classeur **localement** : le fichier n'est envoyé nulle part.

Tout le code est en clair, sans minification, et peut être relu.

## Intégration dans le site

La page est fluide et ne dépasse jamais la largeur qu'on lui donne. Elle reste
lisible de 320 px à 900 px de large.

```html
<iframe
  id="calculateur-energie"
  src="https://fdssit.github.io/calculateur-energie/"
  title="Calculateur de prix moyen de l'énergie – Bruxelles"
  style="width:100%;height:1400px;border:0;border-radius:8px"
  loading="lazy"
  referrerpolicy="no-referrer-when-downgrade"></iframe>
```

### Forcer la langue

La page choisit sa langue dans cet ordre : le paramètre `?lang=` de l'adresse,
puis le choix précédent du visiteur, puis la langue du navigateur, puis le français.

Pour que la page néerlandaise du site affiche directement l'outil en néerlandais,
il suffit d'ajouter le paramètre à l'adresse de l'iframe :

```
src="https://fdssit.github.io/calculateur-energie/?lang=nl"
```

Et `?lang=fr` sur la page française. Une valeur inconnue est ignorée.
Les boutons FR / NL restent actifs : le visiteur peut toujours changer.

### Ajuster la hauteur automatiquement (recommandé)

La hauteur de la page varie beaucoup : quelques centaines de pixels avant le calcul,
plusieurs milliers avec deux graphiques et un tableau de 94 mois. Avec une hauteur
figée, l'iframe affiche sa propre barre de défilement.

La page publie sa hauteur à chaque changement. Pour que l'iframe suive, ajouter
ce script **une seule fois** dans la page qui l'héberge :

```html
<script>
window.addEventListener('message', function (e) {
  if (e.origin !== 'https://fdssit.github.io') return;
  if (!e.data || e.data.type !== 'calculateur-energie:height') return;
  var f = document.getElementById('calculateur-energie');
  if (f) f.style.height = e.data.height + 'px';
});
</script>
```

Le message ne contient qu'un nombre : aucune donnée de la page ne sort.
Le test sur l'origine garantit qu'aucun autre site ne peut redimensionner l'iframe.

Sans ce script, l'outil fonctionne quand même : l'iframe garde sa hauteur fixe
et défile en interne. Prévoir alors au moins 1 800 px.

## Mise en ligne (une seule fois)

1. Déposer tous les fichiers de ce dossier dans le dépôt GitHub, en conservant l'arborescence.
2. **Settings → Pages → Build and deployment**, choisir *Deploy from a branch*,
   branche `main`, dossier `/ (root)`, puis **Save**.
3. Au bout d'une minute, le site est servi à l'adresse indiquée par GitHub.

Adresse de la page d'encodage : la même, suivie de `/encodage/`.

> **La page d'encodage n'est pas protégée.** Une adresse distincte n'est pas un accès
> restreint : toute personne qui connaît le lien peut l'ouvrir. Elle ne peut toutefois
> rien modifier en ligne — elle ne fait que produire un fichier à télécharger.
> Ne pas publier ce lien sur le site.

## Mise à jour mensuelle des prix

1. Ajouter la ligne du mois dans le classeur Excel.
2. Ouvrir la page `/encodage/`, y déposer le classeur.
3. Vérifier les signalements affichés, corriger si nécessaire.
4. Cliquer sur **Télécharger `donnees.json`**.
5. Déposer ce fichier dans le dépôt **`calculateur-energie-donnees`**, à la racine,
   en remplaçant l'ancien.

Le calculateur affiche les nouvelles valeurs au rafraîchissement suivant.
Une procédure détaillée pas à pas existe par ailleurs, destinée à la personne qui encode.

## Format du classeur

Une ligne par mois, dans cet ordre de colonnes :

| Colonne | Contenu | Unité |
|---|---|---|
| A | Mois | `AAAA-MM` |
| B | Mazout | € pour 1 545 L |
| C | Électricité, prix moyen commercial | c€/kWh (réf. 3 500 kWh/an) |
| D | Électricité, tarif social mono-horaire | c€/kWh |
| E | Électricité, tarif social bi-horaire jour | c€/kWh |
| F | Électricité, tarif social bi-horaire nuit | c€/kWh |
| G | Gaz, prix moyen commercial | c€/kWh (réf. 23 260 kWh/an) |
| H | Gaz, tarif social | c€/kWh |

Une cellule vide est admise : le mois est alors signalé comme non couvert
dans le calculateur, au lieu d'être compté dans la moyenne.

## Si le dépôt de données devient inaccessible

Le calculateur essaie successivement : le dépôt de données, puis un `donnees.json`
local s'il existe, puis une copie de secours figée à l'intérieur de `index.html`.
Dans ce dernier cas, la ligne « Données mises à jour le… » passe en orange et
signale que les données peuvent être dépassées. L'outil reste utilisable.

Cette copie de secours ne se met pas à jour toute seule : elle date de la dernière
livraison du code. C'est voulu — elle sert de filet, pas de source.

## Méthode de calcul

La moyenne d'une série sur une période est **pondérée par le nombre de jours**
de chaque mois réellement compris dans la période. Une période du 15/03 au 20/09
compte 17 jours de mars, 31 de mai, 20 de septembre, et ainsi de suite.

Les montants en euros valent `moyenne × consommation`, avec une conversion
particulière pour le mazout, dont le prix de référence est un coût annuel
pour 1 545 L, ramené d'abord à un prix au litre.

## Limites assumées

- **Pas de pondération saisonnière.** Le calcul suppose une consommation constante
  dans le temps. Une période d'hiver est donc sous-estimée, une période d'été surestimée.
  L'écart est de l'ordre de quelques pour cent au gaz.
- **Frais de distribution fixes inclus dans un prix au kWh.** Le prix est établi sur une
  consommation de référence. Multiplier par une consommation très différente introduit
  une erreur égale à la part fixe multipliée par l'écart relatif. La page affiche un
  avertissement au-delà de 40 % d'écart.
- Les deux limites sont rappelées dans la page publique.

## Traductions

Tous les textes des deux langues sont regroupés dans l'objet `T` en haut du script
de `index.html` (`T.fr` et `T.nl`), avec les liens dans l'objet `LINKS` juste au-dessus.
Pour corriger une formulation, modifier la valeur correspondante — aucune autre partie
du code n'est à toucher.
