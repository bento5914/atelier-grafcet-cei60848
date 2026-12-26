# Atelier GRAFCET — CEI 60848

Suite d'applications web autonomes (100 % HTML/JS/CSS local, zéro CDN, compatible Moodle & BYOD) pour l'apprentissage progressif du **GRAFCET (norme CEI 60848)**.

## Accès direct (GitHub Pages)

- **Portail complet (9 exercices) :** `dist/portail_grafcet.html`
- **Exercices individuels autonomes (prêts pour Moodle) :**
  1. `dist/exercices/ex01_wagonnet.html` — Déplacement d'un wagonnet
  2. `dist/exercices/ex02_tete_usinage.html` — Tête d'usinage
  3. `dist/exercices/ex03_transfert_pieces.html` — Transfert de pièces
  4. `dist/exercices/ex04_sciage_tronc.html` — Banc de sciage de tronc d'arbre
  5. `dist/exercices/ex05_porte_coulissante.html` — Porte coulissante automatique
  6. `dist/exercices/ex06_portique_chargement.html` — Portique de chargement / déchargement
  7. `dist/exercices/ex07_ascenseur_4_niveaux.html` — Ascenseur à 4 niveaux avec portes
  8. `dist/exercices/ex08_chaine_embouteillage.html` — Chaîne d'embouteillage à accumulation
  9. `dist/exercices/ex09_carrousel_remplissage.html` — Station de remplissage à carrousel (6 postes)

## Compilation locale pour Moodle

```bash
node build.js
```

Génère automatiquement les 9 fichiers HTML autonomes dans `dist/exercices/` et le portail dans `dist/portail_grafcet.html` (zéro dépendance externe, aucune solution incluse).
