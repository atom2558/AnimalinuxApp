[← Retour au README](../../README.md) · [English](../poses.md) · [Español](../es/poses.md)

# Mascottes animées : poses et dossiers

Une mascotte **avec vie** marche, saute et réagit. L'application affiche une
pose différente selon ce que fait la mascotte.

## Les 15 poses

| Nom | Nombre d'images conseillé | Quand la pose apparaît |
|---|---|---|
| `default` | 1–2 | Debout, immobile (**la seule pose obligatoire**) |
| `idle` | 4–6 | Au repos, en train de respirer ; aussi quand vous tapez |
| `walk` | 6–8 | Quand la mascotte traverse l'écran |
| `greet` | 6 | Elle fait signe quand le pointeur la survole, quand une autre mascotte s'approche ou après avoir frappé le ballon |
| `kiss` | 6 | Elle vous envoie parfois un baiser au lieu de faire signe |
| `jump` | 6 | Quand elle saute ou rebondit |
| `angry` | 6 | Si vous cliquez plusieurs fois de suite sur elle |
| `grab` | 2–4 | Pendant que vous la faites glisser à la souris |
| `fall` | 2–4 | Quand elle tombe après que vous l'avez lâchée |
| `sleep` | 4–8 | Quand elle dort, après un moment d'immobilité ou la nuit |
| `dance` | 6–8 | Quand de la musique joue ou que vous tapez vite et régulièrement |
| `tired` | 4–6 | Quand le processeur tourne à plein régime |
| `worried` | 4–6 | Quand la batterie est faible |
| `surprised` | 4–6 | À l'arrivée d'une notification |
| `stretch` | 6 | Au réveil ou quand vous revenez après une absence |

S'il manque une pose, l'application prend une pose similaire ou `default`.
Vous pouvez commencer avec `default` et `walk`, puis ajouter les autres.

## Créer des poses dans l'éditeur

1. Ouvrez un éditeur : [pixel art](../pixel-editor.md) ou [animation](../animation-editor.md).
2. Dessinez les images de l'action.
3. Saisissez le nom de la pose dans le champ du bas (`walk`, `idle`…).
4. Cliquez sur **💾 Enregistrer la pose** ou appuyez sur `Ctrl+S`.
5. L'éditeur vous propose la prochaine pose manquante.

## Importer un dossier

Si vous avez déjà les PNG, utilisez **⬇ Importer → 📁 Depuis mon PC → Dossier de mascotte…**.
Ce guide est aussi accessible dans l'application : **📖 Comment créer**.

```
my_pet/
├── default/
│   └── frame_0000.png
├── idle/
│   └── frame_0000.png … frame_0003.png
├── walk/
│   └── frame_0000.png … frame_0007.png
└── greet/
    └── frame_0000.png … frame_0005.png
```

- Utilisez des PNG à fond transparent (RGBA). Les formats WebP, GIF et APNG fonctionnent aussi.
- Toutes les images d'une même pose doivent avoir les mêmes dimensions.
- Créez un sous-dossier par pose, en reprenant exactement le nom du tableau.

Vous pouvez aussi importer des packs **Shimeji** (le dossier contenant
`shime1.png`, `shime2.png`…) et des packs `.alpack` du
[catalogue communautaire](https://animalinux-community.web.app).

## Mascottes « Compteur » (clavier et souris)

C'est le troisième type de mascotte, après les mascottes *avec vie* et
*normales (GIF)*. Elle reste sur place et accompagne chaque frappe ou clic.
Un petit panneau affiche le total du jour (`⌨ 1 234 · 🖱 56`).

| Pose | Quand | Conseil |
|---|---|---|
| `default` | Toujours (obligatoire) | Animation au repos ; dessinez aussi le clavier ou le bureau ici |
| `key` | À chaque frappe | Chaque frappe avance d'**une image** ; deux images (patte gauche, patte droite) suffisent à donner l'impression qu'elle tape |
| `key_left` / `key_right` | Facultatif : touche de la moitié gauche ou droite du clavier | Dessinez 1 à 2 images où la patte correspondante descend |
| `click` | À chaque clic de souris | Chaque clic avance d'une image. Sans autre clic, la pose se termine et revient à `default` |

Les poses déterminent ce qui est compté (`key*` pour le clavier, `click` pour
la souris). Vous pouvez aussi le choisir dans le menu **⋯ → Compte :** de sa fiche.
L'application ne détecte les frappes et clics que lorsqu'une mascotte
« Compteur » est sur le bureau. Les autres mascottes ne réagissent pas au
clavier. La touche s'affiche brièvement, puis est oubliée : seul le total du
jour est enregistré.

Créez une mascotte avec **Nouvelle mascotte → Compteur** puis choisissez
l'éditeur guidé de pixel art ou d'animation. Vous pouvez aussi importer un
dossier contenant `default/`, `key/` et/ou `click/` : sans `walk/`,
l'application le reconnaît comme un « Compteur ». Pour un exemple :
`python tools/pets/catmouse.py --pack cat.alpack`.

### Sur un clavier dessiné, chaque touche s'allume à sa place

Pour faire appuyer votre mascotte sur **la même touche** que vous et lui faire
bouger la main quand vous déplacez la souris, dessinez sur **le même canevas** :

| Pose | Quoi dessiner |
|---|---|
| `default` | Le corps **sans les mains** et le clavier, avec autant de touches que vous voulez |
| `paw` | Seulement la patte qui tape, à sa position de repos (image 1 : levée, image 2 : appui). Laissez le reste transparent |
| `mouse` | La main sur la souris (image 1 : au repos, image 2 : appui, image 3 : la souris seule) |
| `paw_left` | Facultatif : cette même main en train de taper. Elle lâche la souris pour les touches de la moitié gauche, sans traverser tout le clavier |

Sur la fiche, ouvrez **⋯ → ⌨ Marquer le clavier de son dessin…** et cliquez
sur les quatre coins du clavier. L'application calcule la position des
touches (clavier complet à cinq rangées ou lettres seules). Tapez dans cette
fenêtre pour vérifier. Ensuite, la touche sur laquelle vous appuyez s'allume
dans le dessin et la patte se déplace jusqu'à elle. Le pack peut aussi définir
une épaule (`rig.arm / mouse_arm / arm_left`) : l'application étire alors le
bras jusqu'à la patte. Exemple complet : `python tools/pets/keycat.py --pack cat.alpack`.

### Un dessin par touche, souris ou tablette graphique

- **Un dessin par touche** (`keys/`) : sur le même canevas, dessinez la mascotte
  qui appuie sur la touche, avec la touche déjà dessinée. Reprenez les noms de
  BongoCat : `KeyQ`, `Num1`, `Space`, `Enter`, `UpArrow`… Quand ce dessin
  s'affiche, la patte au repos (`paw`) est masquée. Si une touche n'a pas de
  dessin, l'application prend le plus proche. Le dossier facultatif `keylit/`
  contient seulement la touche allumée, ce qui permet d'en afficher plusieurs
  en même temps quand vous tapez vite. Trois façons d'ajouter les dessins :
  - Dans l'éditeur, enregistrez la pose sous **`keys/KeyQ`** (ou `keys/q`,
    `keys/space`, `keys/7` ; `keylit/KeyQ` pour la touche allumée).
  - Sur la fiche, choisissez **⋯ → 🖼 Charger un dessin par touche…** et
    sélectionnez un dossier contenant `KeyQ.png`, `Space.png`… et, si vous
    en avez un, le sous-dossier `keylit/`.
  - Avec **Dossier de mascotte…**, importez les dossiers `keys/` et `keylit/`
    placés à côté des poses.
- **Deux animations au choix.** Si la mascotte possède les deux, choisissez
  **Clavier et souris** ou **Tablette graphique** dans le menu d'animation
  de sa fiche (**⋯ → Animation :**). Si elle n'en a qu'une, celle-ci est utilisée.
  - *Clavier et souris* : `keyboard` (le clavier, facultatif : dessinez-le à
    part pour le masquer dans l'autre animation), `paw` et `keys/`, `mouse`
    (au repos, clic gauche, clic droit) et, éventuellement, `mousepad`.
  - *Tablette graphique* (sans clavier) : `tablet`, `pen` (la main qui tient
    le stylet au centre de la zone, au repos puis en appui) et, éventuellement,
    `paw_tablet` (l'autre main sur les boutons, au repos puis en appui).
    Sur la fiche, choisissez **⋯ → ✎ Marquer la tablette de son dessin…**.
    Marquez les quatre coins de la zone de dessin, la pointe du stylet et,
    si vous les avez dessinés, les boutons de clic gauche et droit ainsi
    que ceux qu'actionne l'autre main quand vous tapez. Les mouvements de
    la souris tracent un trait sur la tablette, puis le trait s'efface.
    Chaque frappe allume l'un de ces boutons.
- Dans l'éditeur, le bouton **▾** à côté de **Pose** affiche tous ces calques
  et leurs conseils.
- Redimensionnez la mascotte depuis **⋯ → Taille** : tous ses éléments
  changent de taille ensemble.

### Modèles BongoCat

Avec **Dossier de mascotte…**, importez un dossier de modèle
[BongoCat](https://github.com/ayangweb/BongoCat) contenant `resources/cover.png`
et `resources/left-keys/`, ou importez tout le dossier `models` pour obtenir
une mascotte par modèle. Les dessins et les touches sont repris ; le corps
Live2D reste immobile.
