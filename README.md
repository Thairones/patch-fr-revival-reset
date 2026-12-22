# REVIVAL RESET, patch français

Traduction française non officielle (非公式ファン翻訳) de *REVIVAL RESET*, le visual novel de 楽想目 (Rakusomoku), vendu en japonais sur [Steam](https://store.steampowered.com/app/558010/).

Toute l'histoire est traduite, avec les accents. Il faut posséder le jeu : ce dépôt ne le contient pas.

> Cette page et les notes du patch ne racontent rien de l'histoire.

## Installation

1. Installe le jeu depuis Steam (version 1.01) et ferme-le.
2. Télécharge le zip sur la page [Releases](../../releases/latest) et décompresse-le entièrement, où tu veux.
3. Double-clique sur `Installer.bat`. Il trouve le jeu tout seul ; sinon, il te demande le chemin du dossier.
4. Lance le jeu depuis Steam et choisis **NEW GAME**. Une sauvegarde faite en japonais peut reprendre au mauvais endroit.

Pour revenir au japonais, double-clique sur `Desinstaller.bat`.

Windows peut afficher un avertissement, car les `.bat` ne sont pas signés. Leur contenu se lit dans le Bloc-notes, comme `donnees/patch.ps1`, qui fait tout le travail.

## Commandes

| Action | Touche |
|---|---|
| Avancer | clic gauche ou Espace |
| Menu | clic droit |
| Relire le texte passé | molette vers le haut |
| Avance rapide | Ctrl |

L'auteur déconseille la touche Entrée : elle saute des effets importants.

Le menu du clic droit est une image, restée en japonais. Dans l'ordre : sauvegarder, charger, relire le texte, personnages, règles (plus tard dans l'histoire), retour au titre.

Quand tu verras le générique, ouvre `AIDE-APRES-LE-GENERIQUE.txt`, dans le zip. Pas avant.

## Ce qui reste en japonais

- les textes dessinés dans les images : menus, noms des personnages, certains écrans ;
- la chanson en vidéo ;
- le nom des sites remerciés dans le générique.

## Ce qui n'est pas vérifié

Le patch n'a pas été joué en entier. Des contrôles automatiques ont vérifié les codes du moteur, la longueur des lignes et l'installation, et seul le début de l'histoire a défilé en jeu. Il peut donc rester des erreurs, des phrases maladroites ou un blocage. Si tu en trouves, ouvre une [Issue](../../issues) avec une capture d'écran, et cache ce qui dévoile l'histoire.

## Comment ça marche

L'installateur lit ton `nscript.dat`, vérifie que c'est bien celui de la version 1.01, en garde une copie (`nscript.dat.japonais`), puis reconstruit le script français. `patch.dat` ne contient que le texte français et des renvois vers ton propre fichier, donc aucun texte japonais du jeu. Deux polices sont ajoutées pour dessiner les accents.

La traduction a été faite du japonais au français avec l'aide de Claude (Anthropic).

## Crédits et licences

*REVIVAL RESET* appartient à 楽想目 (http://rakusomoku.web.fc2.com/). Ce patch est une œuvre de fan, faite sans la participation de l'auteur. Si l'auteur souhaite son retrait, une Issue suffit.

このパッチは非公式のファン翻訳です。ゲーム本体のデータは含まれていません。作者様が公開の停止をご希望の場合は、Issueにてお知らせください。すぐに削除いたします。

Les polices viennent de UmePlus Gothic et de M+ 1p. Leurs licences autorisent la modification et la redistribution ; elles sont dans `LICENCES-POLICES.txt`.
