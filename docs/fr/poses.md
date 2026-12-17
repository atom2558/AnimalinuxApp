[← Retour au README](../../README.md) · [English](../poses.md) · [Español](../es/poses.md)

# Mascottes vivantes : poses et dossiers

Une mascotte **vivante** marche, saute et réagit. L’application choisit la
pose à afficher selon l’action de la mascotte.

## Les 15 poses

| Nom | Images conseillées | Quand la pose est utilisée |
|---|---|---|
| `default` | 1–2 | Debout, sans action (**la seule pose obligatoire**) |
| `idle` | 4–6 | Au repos, en train de respirer ; aussi pendant la frappe |
| `walk` | 6–8 | En marchant à l’écran |
| `greet` | 6 | En faisant signe : curseur au-dessus, autre mascotte à proximité ou après avoir tapé dans le ballon |
| `kiss` | 6 | En envoyant parfois un baiser au lieu de faire signe |
| `jump` | 6 | En sautant et en rebondissant |
| `angry` | 6 | Après de nombreux clics de suite sur la mascotte |
| `grab` | 2–4 | Quand vous la faites glisser avec la souris |
| `fall` | 2–4 | En tombant après avoir été lâchée |
| `sleep` | 4–8 | En dormant, après un temps d’immobilité ou la nuit |
| `dance` | 6–8 | Quand de la musique joue ou quand vous tapez vite et régulièrement |
| `tired` | 4–6 | Quand le processeur est au maximum |
| `worried` | 4–6 | Quand la batterie est faible |
| `surprised` | 4–6 | À l’arrivée d’une notification |
| `stretch` | 6 | Au réveil ou à votre retour après une absence |

S’il manque une pose, l’application en affiche une semblable ou utilise
`default`. Vous pouvez commencer avec `default` et `walk`, puis ajouter les
autres peu à peu.

## Créer des poses dans l’éditeur

1. Ouvrez l’éditeur [de pixels](../pixel-editor.md) ou [d’animation](../animation-editor.md).
2. Dessinez les images de l’action.
3. Saisissez le nom de la pose dans le champ en bas (`walk`, `idle`…).
4. Cliquez sur **💾 Enregistrer la pose** ou appuyez sur `Ctrl+S`.
5. L’éditeur propose la prochaine pose manquante.

## Importer un dossier

Si vous avez déjà les PNG, choisissez
**⬇ Importer → 📁 Depuis mon PC → Dossier de mascotte…** (ce guide est aussi
disponible dans l’application via **📖 Comment créer**).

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

- Utilisez des PNG à fond transparent (RGBA). Les formats WebP, GIF et APNG
  fonctionnent aussi.
- Toutes les images d’une même pose doivent avoir les mêmes dimensions.
- Créez un sous-dossier par pose, en reprenant les noms du tableau sans les
  traduire.

Vous pouvez aussi importer des packs **Shimeji** (le dossier qui contient
`shime1.png`, `shime2.png`…) et des packs `.alpack` du
[catalogue communautaire](https://animalinux-community.web.app).

## Mascottes Compteur (clavier et souris)

Le Compteur est le troisième type de mascotte, à côté de *Vivante* et
*Normale (GIF)*. Il reste en place, réagit à chaque touche et clic, et affiche
le total de la journée sur un petit panneau (`⌨ 1 234 · 🖱 56`).

| Pose | Quand | Astuce |
|---|---|---|
| `default` | Toujours (obligatoire) | Animation au repos ; dessinez aussi le clavier ou le bureau dans cette pose |
| `key` | À chaque frappe | Chaque touche fait avancer d’**une image** ; deux images (patte gauche et patte droite) suffisent pour simuler la frappe |
| `key_left` / `key_right` | Facultatif : touche à gauche ou à droite du clavier | Une ou deux images où la patte correspondante s’abaisse |
| `click` | À chaque clic | Chaque clic fait avancer d’une image ; si les clics s’arrêtent, la pose se termine avant le retour à `default` |

La mascotte compte selon ses poses (`key*` pour le clavier, `click` pour la
souris) ou selon le réglage de sa carte (**⋯ → Compte :**). L’écoute du clavier
et de la souris est active uniquement lorsqu’une mascotte Compteur est sur le
bureau. Les autres mascottes ne réagissent jamais au clavier. Chaque touche
s’affiche un instant, puis est oubliée : seul le total du jour est enregistré.

Créez une mascotte via **Nouvelle mascotte → Compteur** (éditeur de pixels ou
d’animation guidé), ou importez un dossier avec `default/`, `key/` et/ou
`click/`. Sans `walk/`, l’application la reconnaît comme Compteur.
Exemple : `python tools/pets/catmouse.py --pack cat.alpack`.

### Clavier : afficher chaque touche à sa place

Pour que la mascotte appuie sur **la même touche** que vous sur un clavier
dessiné et déplace sa main quand vous bougez la souris, dessinez sur
**la même toile** :

| Pose | Quoi dessiner |
|---|---|
| `default` | Le corps **sans les mains** et le clavier, avec autant de touches que souhaité |
| `paw` | Uniquement la patte qui tape, à sa place au repos (image 1 : relevée ; image 2 : en train d’appuyer) ; le reste est transparent |
| `mouse` | La main sur la souris (image 1 : au repos ; image 2 : en train de cliquer ; image 3 : souris seule) |
| `paw_left` | Facultatif : la même main qui tape après avoir lâché la souris pour les touches de la moitié gauche, afin que le bras ne traverse pas tout le clavier |

Dans la carte de la mascotte, choisissez
**⋯ → « ⌨ Marquer le clavier de son dessin… »**, puis cliquez sur ses quatre
coins. L’application détermine la place de chaque touche (clavier complet à
cinq rangées ou lettres uniquement). Tapez dans cette fenêtre pour vérifier.
À l’usage, la touche pressée s’allume sur le dessin et la patte s’y déplace.
Le pack peut aussi définir une épaule (`rig.arm / mouse_arm / arm_left`) :
l’application étire alors le bras jusqu’à la patte.
Exemple complet : `python tools/pets/keycat.py --pack cat.alpack`.

### Un dessin par touche, souris ou tablette graphique

- **Un dessin par touche** (`keys/`) : sur la même toile, dessinez la
  mascotte en train d’appuyer sur la touche, déjà peinte. Les noms suivent
  BongoCat : `KeyQ`, `Num1`, `Space`, `Enter`, `UpArrow`… Tant que ce dessin
  est affiché, la patte au repos (`paw`) est masquée. Pour une touche qui n’a
  pas son propre dessin, le plus proche est utilisé. Le dossier facultatif
  `keylit/` ne contient que la touche allumée : plusieurs peuvent ainsi
  s’allumer en même temps lors d’une frappe rapide. Trois méthodes :
  - dans l’éditeur, enregistrez la pose sous **`keys/KeyQ`** (ou `keys/q`,
    `keys/space`, `keys/7` ; `keylit/KeyQ` pour la touche allumée) ;
  - sur la carte, sélectionnez **⋯ → « 🖼 Charger un dessin par touche… »**
    et choisissez un dossier avec `KeyQ.png`, `Space.png`… et éventuellement
    un sous-dossier `keylit/` ;
  - via **Dossier de mascotte…**, placez les sous-dossiers `keys/` et
    `keylit/` à côté des poses.
- **Deux animations au choix.** Si la mascotte possède les deux,
  sélectionnez **Clavier et souris** ou **Tablette graphique** dans
  **⋯ → Animation :**. Si elle n’en a qu’une, celle-ci est utilisée.
  - *Clavier et souris* : `keyboard` (facultatif ; dessiné à part, il est
    masqué dans l’autre animation), `paw` et `keys/`, `mouse` (repos, clic
    gauche, clic droit) et `mousepad` (facultatif).
  - *Tablette graphique* (sans clavier) : `tablet`, `pen` (la main tenant le
    stylet au milieu de la zone : au repos ou en appui) et `paw_tablet`
    (l’autre main sur les boutons : au repos ou en appui, facultatif).
    Dans la carte, choisissez **⋯ → « ✎ Marquer la tablette de son dessin… »**
    pour indiquer les quatre coins de la zone, la pointe du stylet et,
    facultativement, les boutons de clic gauche et droit ainsi que ceux que
    presse l’autre main quand vous tapez. La trace des mouvements de la
    souris apparaît puis s’efface sur la tablette. Chaque touche allume l’un
    de ces boutons.
- Dans l’éditeur, le bouton **▾** à côté de « Pose » liste les calques et
  donne des conseils pour les utiliser.
- Redimensionnez la mascotte via **⋯ → Taille** : tous ses éléments changent
  d’échelle ensemble.

### Modèles BongoCat

Via **Dossier de mascotte…**, importez un dossier de modèle
[BongoCat](https://github.com/ayangweb/BongoCat) contenant
`resources/cover.png` et `resources/left-keys/`, ou le dossier `models` regroupant
plusieurs modèles (une mascotte par modèle). L’application utilise le dessin
et les touches du modèle. Le corps Live2D, lui, reste immobile.
