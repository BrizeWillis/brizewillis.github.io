# Le site pixelabsgames.com

Le site du studio PixeLabs Games, publié par GitHub Pages depuis `main` (domaine dans `CNAME`). Avec `.nojekyll`,
chaque fichier du dépôt est servi tel quel, celui-ci compris. Le dépôt est public : rien de privé ici (mot de passe,
clé, code cadeau en clair, coordonnées en plus de celles des mentions légales).

## Qui fait quoi (choix de Cédric, 6 décembre 2026)

- **La carte d'un jeu est à deux endroits depuis le 26 décembre 2026** : `index.html` et `en/index.html`, l'accueil en
  anglais (carte de Cédric « Oui, les deux »). Partout où cette page dit « sa carte », c'est dans les deux, dans la même
  pull request. Un jeu qui n'existe qu'en français n'a pas de carte en anglais.
- **Chaque jeu tient sa page, sa carte de l'accueil, ses images, ses codes cadeaux et ses parties de la
  confidentialité et des conditions d'utilisation.** Double Six, son projet Claude : sa page, dans ses deux langues
  (`double-six/` et `en/double-six/`), sa carte dans `index.html`, `assets/double-six-*` et la partie
  `id="double-six"` de la confidentialité, dans ses deux langues aussi (`confidentialite/index.html` et
  `en/privacy/index.html`), comme celle des conditions d'utilisation quand il l'écrira (`conditions/index.html` et
  `en/terms/index.html`). Patchwork Party, son projet : sa page, dans ses deux langues (`patchwork-party/` et
  `en/patchwork-party/`), sa carte et ses parties
  `id="patchwork-party"`. Yatzy Home, son projet (« Projet Yams ») : sa page, dans ses deux langues (`yatzy-home/` et
  `en/yatzy-home/`), sa carte dans `index.html`, `assets/yatzy-home-*` et ses parties `id="yatzy-home"` de la
  confidentialité et des conditions d'utilisation, dans leurs deux langues. Il n'a pas de codes cadeaux : sa page n'a
  pas de partie « Codes cadeaux en cours ». Belote Home, son projet : tout `belote/`, en français seulement (le jeu
  n'existe qu'en français), `assets/belote-home-*`, puis sa carte et ses parties avant sa sortie.
- **L'assistant du studio** (son projet Claude, « Studio PixeLabs Games », depuis le 12 décembre 2026) tient tout le
  reste : l'accueil hors cartes des jeux, la confidentialité et les conditions d'utilisation hors parties des jeux, les
  mentions légales, `app-ads.txt`, `404.html`, `assets/style.css`, le haut et le bas des pages.
- Les conditions d'utilisation (Cédric, 9 décembre 2026 : « Oui, Patchwork d'abord ») ont une partie commune à tous
  les jeux (les achats, l'achat qui ne marche pas, jouer loyalement, l'arrêt d'un jeu, un désaccord), puis une partie
  par jeu. Ce qu'elles promettent engage le studio : une partie commune ne change qu'avec l'accord de Cédric, et une
  partie de jeu suit le jeu (prix, offres, abonnement, cadeaux et leurs chances). Elles suivent la loi, sans rien
  promettre de plus pour un changement d'avis (choix de Cédric, le même soir) ; jamais « aucun remboursement » ni
  « tous les achats sont définitifs », les phrases que les associations de consommateurs attaquent.
- Un changement commun (style, haut ou bas des pages) se fait sans changer l'aspect des autres pages, et se dit dans
  la pull request.

## Comment travailler

- Partir du dernier `main` : plusieurs projets écrivent ici.
- Une branche par travail, une pull request en français (« Double Six : … »), que Claude fusionne lui-même sans
  attendre (accord de Cédric du 11 novembre 2026), puis il dit à Cédric en une ligne ce qui a changé, avec le lien.
- Ne fusionner que ses propres pull requests, jamais celle de quelqu'un d'autre : le dépôt est public.
- Pas de robot ni de modèle de pull request. Après la fusion, vérifier en ligne avec `curl` (code 200, le bon `?v=`
  de l'image) : la mise en ligne prend une ou deux minutes. Une page est en ligne quand le fichier servi est celui de
  `main` (`diff <(git show origin/main:page/index.html) <(curl -s https://pixelabsgames.com/page/)`) : `grep` rate
  les textes français, à cause des espaces insécables (fiche n° 77 de Double Six).

## Ce qui ne bouge pas

- La balise `google-site-verification` en tête de chaque page : la Play Console vérifie le site par elle.
- Les adresses où mènent les applis et les consoles : https://pixelabsgames.com/confidentialite/ (une partie par jeu,
  son ancre est le nom du jeu), l'ancre `des-de-plateau` dans le titre Double Six de la confidentialité (le message
  RGPD d'AdMob de Double Six y mène), et https://pixelabsgames.com/double-six/#codes (le lien de l'appli y arrive).
  Leurs versions anglaises aussi, données au projet Double Six : https://pixelabsgames.com/en/privacy/ (mêmes
  ancres) et https://pixelabsgames.com/en/double-six/#codes. Et les conditions d'utilisation,
  https://pixelabsgames.com/conditions/ et https://pixelabsgames.com/en/terms/ (mêmes ancres que la confidentialité) :
  la Play Console les montre sur la fiche de chaque jeu qui les donne, dans le monde entier à partir du 1er mars 2027.
  Celles de Yatzy Home : https://pixelabsgames.com/confidentialite/#yatzy-home et
  https://pixelabsgames.com/en/privacy/#yatzy-home (le bouton « Politique de confidentialité » de ses Paramètres).
- `app-ads.txt` (AdMob le lit), `CNAME`, `.nojekyll`.
- `robots.txt` et `sitemap.xml` (24 décembre 2026) : la liste des pages que Google peut montrer. Une page neuve y ajoute sa
  ligne, dans la même pull request ; une page en `noindex` n'y va pas.
- https://pixelabsgames.com/belote/table/ : la page où mène une invitation de Belote Home quand le jeu n'est pas sur le
  téléphone (le jeu écrit cette adresse dans chaque lien et chaque code à scanner ; le secret de la table est après le `#` et
  ne part jamais chez le site). Aucun script d'un autre site sur cette page : il pourrait lire ce secret.
- https://pixelabsgames.com/yatzyhome (27 décembre 2026) : l'adresse courte que Yatzy Home met dans « Partager le lien » ; elle mène
  tout droit à sa fiche Google Play. Des messages déjà envoyés la portent : elle ne change plus. En `noindex`, hors de
  `sitemap.xml` ; ce n'est pas la page du jeu, qui reste `yatzy-home/`.
- https://pixelabsgames.com/belote/cartes-de-paris-sources.zip : les sources des dessins de Belote Home sous licence LGPL 2.1
  (figures de David Bellot). La licence demande que cette adresse marche tant que le jeu se distribue ; les crédits du jeu et
  sa fiche Google Play la donnent.
- `.well-known/assetlinks.json` : Android y lit quelles applis ouvrent les liens de pixelabsgames.com (nom de l'appli et empreintes
  SHA-256, publiques). Tenu par l'assistant du studio ; un jeu lui donne ses empreintes par une fiche. Une ligne retirée ou
  fausse, et les liens d'invitation s'ouvrent dans le navigateur au lieu du jeu.
- `jeux/pubs.json` : l'interrupteur des pubs (idée de Cédric, 23 décembre 2026). Chaque jeu le lit : `true`, ses pubs sont
  permises ; `false`, il n'en demande aucune. Seul l'assistant du studio le change, quand Cédric le demande ou pour
  protéger ses comptes. Rien d'autre dedans que ces mots, et ni la raison ni la date dans un commit ou une pull
  request : le dépôt est public. Un changement met jusqu'à dix minutes à arriver (cache de GitHub Pages).

## Les pages en deux langues

- L'accueil a sa version anglaise, `en/index.html` (Cédric, 26 décembre 2026) : mêmes parties, mêmes ancres ; le haut
  des pages anglaises y mène.
- Six autres pages ont la leur : la confidentialité, `confidentialite/` (où mènent les applis) et
  `en/privacy/`, et la page de Double Six, `double-six/` et `en/double-six/` (demandées par Cédric le 6 décembre
  2026), puis les conditions d'utilisation, `conditions/` et `en/terms/` (9 décembre 2026), puis la page de Yatzy Home,
  `yatzy-home/` et `en/yatzy-home/` (sortie le 17 décembre 2026), puis la page de Patchwork Party, `patchwork-party/` et
  `en/patchwork-party/` (le jeu sort en français et en anglais : Cédric, 19 décembre 2026), puis la feuille de score à imprimer
  de Yatzy Home, `yatzy-home/feuille-de-score/` et `en/yatzy-home/score-sheet/` (26 décembre 2026). Les deux langues ont les
  mêmes parties et les mêmes ancres (`codes` compris). Chacune a en haut un lien vers l'autre (« English version »,
  « Version française »), et chaque page française en a un aussi là où arrivent les applis : sous le titre de chaque
  jeu de la confidentialité et des conditions d'utilisation, dans l'encadré des codes de Double Six. Un nouveau jeu a
  ses parties de la confidentialité et des conditions d'utilisation dans les deux langues, avec ce lien.
- Chaque paire a ses balises `hreflang` : `fr`, `en`, et `x-default` vers la page anglaise, la langue que comprennent
  le plus de joueurs étrangers ; `og:locale` en `fr_FR` et `en_US`.
- Tout changement de l'une se fait aussi dans l'autre, dans la même pull request : un code cadeau qui arrive ou qui
  finit, une nouvelle version, un nouveau jeu. Les dates « Dernière mise à jour » et « Last updated » de la
  confidentialité restent les mêmes, comme celles des conditions d'utilisation.
- En anglais : l'orthographe américaine, celle des applis et de leurs fiches Google Play en anglais (color, favorite,
  personalized ; « December 14, 2026 »), l'apostrophe ’, les guillemets “ ”, pas d'espace avant « : ». Un nom vu dans
  un jeu s'écrit comme le jeu l'affiche en anglais, avec sa traduction entre parenthèses s'il n'est pas en anglais
  (un jeu qui n'existe qu'en français).

## Écrire

- Français, en « vous ». Espace insécable (U+00A0) avant « : », « ; », « ! », « ? » et à l'intérieur des « » ;
  apostrophe ’ (U+2019), jamais '. Pour remplacer un texte, le chercher avec ces caractères.
- Le site suit la fiche Google Play de chaque jeu (icône, version, description, nouveautés) : à chaque nouvelle
  version, mettre sa page (dans ses deux langues) et sa carte de l'accueil à jour de soi-même, sans attendre qu'on le
  demande.
- Une image changée garde son nom de fichier et prend `?v=<version du jeu>` partout où elle sert (accueil et pages).
  L'icône d'un jeu : l'adresse `og:image` de sa fiche publique, en `=s512`, réduite à 440 × 440 en JPEG.
- Une vidéo se pose en fichier du site (`<video>`, MP4 H.264 de 720 px de large, environ 2 Mo, `preload="metadata"`, une
  image d'attente), jamais par le lecteur YouTube : il peut déposer des cookies, et la confidentialité promet que le
  site n'en dépose aucun.

## Codes cadeaux

- Une partie « Codes cadeaux en cours » (`id="codes"` ; « Current gift codes » en anglais), juste avant le bouton
  « Télécharger sur Google Play ». Le lendemain du dernier jour d'un code, sa ligne devient « Aucun code en ce
  moment. » (« No codes right now. ») ; le titre, le lien « English version » de la page française et la ligne « Pour
  l'utiliser… » (« To use it… ») restent.
- Rien sur Discord ni sur les réseaux sans le « validé » de Cédric sur le texte exact.
- Les codes de Patchwork Party sont dans `patchwork-party/codes.json`, en empreintes seulement (voir `README.md`).
