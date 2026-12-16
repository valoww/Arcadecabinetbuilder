# 🕹️ Arcade Cabinet Builder

Application **HTML unique et autonome** pour concevoir une borne d'arcade en 3D et générer des **plans de découpe 1:1 en mm**, prêts pour l'atelier.

## 🚀 Utilisation

Ouvrir **`index.html`** dans un navigateur (connexion internet requise pour les CDN Three.js / pdf.js).

En ligne : https://valoww.github.io/Arcadecabinetbuilder/ *(après activation de GitHub Pages)*

## ✨ Fonctionnalités

- **9 modèles de bornes** : MAME, Jeutel, Vewlix, Lowboy, Bartop, Sega Astro City, Taito Egret II, Quiz Machine, profil personnalisé
- **Éditeur de profil** façon CAO : outils Déplacer / Ligne / Courbe, image gabarit, Ctrl+Z — le contour dessiné devient les 2 flancs et pilote toute la borne
- **Vue 3D interactive** (Three.js + OrbitControls) : textures bois, T-molding, artworks, mode nuit, fil de fer, cotes
- **🧍 Mode démo** : joueurs 3D (1,75 m) devant la borne, animés, en nombre égal aux joysticks
- **📺 Écran attract animé** : scène façon jeu de combat (sprites 2 images, INSERT COIN clignotant)
- **🌈 Ruban LED RGB animé** : couleurs défilantes sur marquee, panel et façade + mode nuit
- **🎨 Artworks auto stylés** : dégradés, rayures, texte incliné — générés d'après tes couleurs
- **5 finitions** : noir mat, blanc, bois brut, bois foncé, rouge racing, noir néon, métal brossé, couleur unie
- **Panel** : Vewlix 8, Sanwa 6, Sega 2×4, **SF2 courbé, Sega Astro 2×6, HitBox**, ou import JSON
- **🔊 Accessoires** : haut-parleurs grillagés, tiroir clavier, support casque
- **📐 Plan de découpe 1:1** avec zoom, cotes, repères de perçage, récapitulatif des pièces
- **Exports** : PNG haute définition, SVG vectoriel (mm réels), DXF (découpe laser / CNC), impression
- **Sauvegarde / ouverture** de projet JSON + import de projet **Arcade Pad Builder**
- **Import PDF** : lecture automatique des cotes d'un plan coté (H, P, épaisseur MDF, diagonale écran)
- **🧾 Devis + liste de courses** : prix estimés de tout le matériel
- **📋 Fiches de fabrication imprimables** : une fiche par pièce + tableau de perçages
- **💾 Sauvegarde automatique** (localStorage) et **🔗 partage par lien**
- **❓ Aide intégrée** en bon français

## ⚙️ Paramètres réglables

- Dimensions : hauteur, largeur intérieure, profondeur, épaisseur MDF (12–25 mm)
- Inclinaisons : écran (0–25°), panel (0–20°), fronton (−30 à +25°)
- Écran : 19–32″, formats 4:3 / 16:9 / 16:10
- Panel : 1–2 joueurs, layouts Vewlix 8 / Sanwa 6 / Sega 2×4, couleurs joystick et boutons, LED, monnayeur
- Artworks : marquee, side arts, bezel, panel (texte ou image)

## 🛠️ Technique

- HTML / CSS / JavaScript vanilla, un seul fichier, zéro build
- Three.js r160 via importmap, pdf.js 3.11.174
- Géométrie : 1 unité = 1 mm, profil du flanc paramétrique (rôles structurants)
