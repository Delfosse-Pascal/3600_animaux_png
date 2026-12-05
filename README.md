# 3600 Animaux PNG — Site statique hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 3600_animaux_png »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/3600_animaux_png/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | HTML : 2 · sous-dossiers (non versionnés) : 60 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Galerie statique générée automatiquement, navigable hors-ligne depuis le système
de fichiers local (`file://`). Aucun framework, aucune dépendance JS externe
nécessaire au fonctionnement.

## Ouverture locale

Double-cliquer sur `index.html` à la racine. Tous les navigateurs récents (Chrome,
Firefox, Edge) lisent directement le site depuis le disque.

## Arborescence

```
3600_animaux_png/
├── index.html                            ← Accueil racine
├── README.md                             ← Ce fichier
├── image/
│   ├── index.html                        ← Hub des 60 collections (page 1/2)
│   ├── page-2.html                       ← Hub page 2/2
│   ├── Page_Animaux_001/
│   │   ├── index.html                    ← Galerie page 1 (50 images)
│   │   ├── page-2.html                   ← Galerie page 2 (10 images)
│   │   ├── 01.png ... 60.png             ← Médias (non régénérés)
│   ├── Page_Animaux_002/
│   │   └── ... (idem)
│   └── ... (60 dossiers au total)
└── musique/
    ├── index.html                        ← Lecteur audio (7 pistes)
    └── Musique (1).mp3 ... Musique (7).mp3
```

- **124 pages HTML produites**
- **3 607 médias indexés** (3 600 images + 7 pistes audio)
- **60 collections** d'images animales + 1 collection musique

## Fonctionnalités

### Trois menus centrés horizontalement sur chaque page

1. **Menu principal** — 11 entrées vers le site distant de Pascal Delfosse
   (ouverture dans un nouvel onglet, nécessite Internet).
2. **Menu réseaux sociaux** — Pinterest, Flickr, Tumblr, X, YouTube.
3. **Barre d'outils** — `Musique` (fenêtre flottante 480×380), `Police`
   (cycle 5 polices), `Accueil` (retour à la racine), `Mode clair/sombre`.

Le centrage est garanti par un triple verrouillage : règles CSS `!important`
inline, attribut `style=""` sur chaque élément, et application JS one-shot via
`element.style.setProperty(prop, value, 'important')` au `DOMContentLoaded`.

### Galeries média

- Grille adaptative `grid-template-columns: repeat(auto-fill, minmax(180px, 1fr))`.
- Sous chaque image : nom de fichier + taille (Ko / Mo).
- **Lightbox** : clic sur une image → affichage plein écran. Touches
  <kbd>←</kbd> <kbd>→</kbd> pour naviguer, <kbd>Échap</kbd> pour fermer,
  clic sur le fond noir pour fermer aussi.
- Audio/vidéo : lecteurs HTML5 natifs avec `preload="none"`.

### Pagination

Au-delà de 50 médias dans un dossier, scission automatique en pages de 50.
Navigation : `Précédent`, numéros de page (la page courante en surbrillance,
non cliquable), `Suivant`.

### Persistance

- Mode clair/sombre stocké dans `localStorage["theme"]`.
- Index de police courante stocké dans `localStorage["font-idx"]`.
- Les deux préférences survivent à un rechargement et sont appliquées dès le
  `DOMContentLoaded`.

### Variation visuelle

Chaque page possède une mise en page distincte (déterministe, basée sur un
hash MD5 du nom de section + numéro de page). Variation sur :

- Forme des tuiles (carré arrondi, cercle, hexagone, losange, trapèze, rectangle).
- Gradient d'en-tête (six combinaisons des quatre couleurs bleu/jaune/rouge/vert).
- Motif d'arrière-plan (lignes diagonales, radial, etc.).

## Ressources externes (échec silencieux)

Toutes les balises pointant vers `filedn.eu` portent `onerror="this.remove()"`
et le site reste pleinement fonctionnel sans accès Internet : CSS, JS et
contenu interactif sont **inlinés** dans chaque page HTML. Les ressources
externes ne sont qu'un enrichissement décoratif.

Le script `menu.js` distant est **exclu** du chargement : il exécutait
`header.innerHTML = menuContent + header.innerHTML`, ce qui détruisait les
boutons de la barre d'outils. Le menu principal est reproduit en HTML inline.

## Table de mapping du menu principal

Validation HTTP réalisée le 2026-05-31. Toutes les cibles retournent `200 OK`.

| Label menu       | URL retenue                                                                                  | Statut HTTP | Source du mapping                         |
|------------------|----------------------------------------------------------------------------------------------|-------------|-------------------------------------------|
| Accueil          | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index.html                                          | 200         | racine                                    |
| Menu Rapide      | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index.html                                          | 200         | fallback racine (aucun équivalent réel)   |
| Aleatoire        | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/sitealeatoire/index.html                            | 200         | `index_links.js` L919                     |
| Mes Bannieres    | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Bannieres_De_Pascal/index.html                  | 200         | `index_links.js` L1491                    |
| Musique Pascal   | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/La_Musique_Libre/index.html                         | 200         | `index_links.js` L835                     |
| Menu Sociaux     | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/menusociaux/index.html                              | 200         | `index_links.js` L1199                    |
| Mon Arts         | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Toiles_De_Pascal/index.html                     | 200         | `index_links.js` L811                     |
| Video en ligne   | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Video_En_Ligne/index.html                           | 200         | `index_links.js` L999                     |
| Clips Video      | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/clipenligne/index.html                              | 200         | `index_links.js` L607                     |
| Folie De Pascal  | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Index_De_Folie_De_Pascal/index.html                 | 200         | `index_links.js` L2335                    |
| Illution Optique | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/300_illusions_Optiques/index.html                   | 200         | `index_links.js` L1699                    |

## Récapitulatif chiffré

- Pages HTML : **124**
- Médias indexés : **3 607**
- Collections : **60** dossiers d'images + 1 dossier musique
- Liens internes cassés : **0** (sur les 124 pages)
- Pages orphelines : **0** (toutes atteignables depuis `/index.html`)
- Idempotence build : **vérifiée** (deux passes successives produisent des
  fichiers strictement identiques au niveau octet)
