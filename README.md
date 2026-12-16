# 🕹️ Arcade Cabinet Builder

Application **HTML unique et autonome** pour concevoir une borne d'arcade en 3D et générer des **plans de découpe 1:1 en mm**, prêts pour l'atelier.

## 🚀 Utilisation

Ouvrir **`index.html`** dans un navigateur (connexion internet requise pour les CDN Three.js / pdf.js).

En ligne : https://valoww.github.io/Arcadecabinetbuilder/ *(après activation de GitHub Pages)*

## ✨ Fonctionnalités

- **6 modèles de bornes** : MAME Classique, Jeutel (France), Vewlix (Japon), Lowboy, Bartop, profil personnalisé
- **Éditeur de profil** façon CAO : outils Déplacer / Ligne / Courbe, image gabarit, Ctrl+Z — le contour dessiné devient les 2 flancs et pilote toute la borne
- **Vue 3D interactive** (Three.js + OrbitControls) : textures bois, T-molding, artworks, mode nuit, fil de fer, cotes
- **🧍 Mode démo** : joueurs 3D (1,75 m) devant la borne, animés, en nombre égal aux joysticks
- **Écran animé** style borne d'arcade rétro
- **📐 Plan de découpe 1:1** avec zoom, cotes, repères de perçage, récapitulatif des pièces
- **Exports** : PNG haute définition, SVG vectoriel (mm réels), DXF (découpe laser / CNC), impression
- **Sauvegarde / ouverture** de projet JSON + import de projet **Arcade Pad Builder**
- **Import PDF** : lecture automatique des cotes d'un plan coté (H, P, épaisseur MDF, diagonale écran)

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
