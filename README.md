# HDRI Sky KPI Viewer

Application web interactive pour explorer une HDRI de ciel (format Radiance `.hdr`) et en extraire des **KPIs photométriques**. Tout est calculé dans le navigateur, directement depuis les données HDR en virgule flottante.

![Aperçu](docs/screenshot.png)

**HDRI incluse :** *Qwantani — mid-morning* (1024 × 512, RGBE 32 bits), Poly Haven, CC0.

## Fonctionnalités

- **Visionneuse 360°** (three.js) : on fait tourner la vue en glissant, on zoome à la molette. Tone mapping ACES et curseur d'exposition.
- **Repère du soleil**, détecté automatiquement, dans la vue 3D et sur la panorama.
- **Panorama équirectangulaire cliquable** : lecture de l'élévation, de l'azimut et de la luminance du point visé. Un clic oriente la vue 3D sur ce point.
- **Décalage Nord** pour convertir l'azimut image en azimut géographique.
- **Chargement de n'importe quel autre `.hdr`**, avec recalcul instantané de tous les KPIs.
- **Graphiques** : histogramme de luminance (en part de la sphère) et profil de luminance par élévation, avec tableaux de données.

## KPIs calculés

| KPI | Méthode |
|---|---|
| Élévation / azimut du soleil | Centroïde (pondéré par la luminance) des pixels > 50 % du pic |
| Plage dynamique (EV) | log₂(L<sub>max</sub> / L<sub>min>0</sub>) |
| Part d'énergie du soleil | Rayonnement dans un cône de 3° autour du soleil / total de la sphère |
| Fraction diffuse | Éclairement horizontal hors soleil / éclairement horizontal global |
| Ratio ciel / sol | Luminance moyenne de l'hémisphère haut / de l'hémisphère bas |
| Température de couleur du ciel | XYZ du ciel diffus (sRGB linéaire), puis formule de McCamy |
| Exposition suggérée | log₂(0,18 / moyenne logarithmique de la luminance) |
| Luminance de crête, éclairement horizontal | ∫ L·cos θ dω, en unités relatives |

Toutes les intégrales sont pondérées par l'angle solide des pixels (sin θ). Les luminances sont en **unités relatives**, car la HDRI n'est pas calibrée en cd/m². Les ratios et pourcentages, eux, ne dépendent pas de cette échelle.

### Valeurs pour Qwantani mid-morning

Élévation du soleil ≈ 40°, plage dynamique ≈ 21,6 EV, part du soleil ≈ 73 %, fraction diffuse ≈ 13 %, ratio ciel/sol ≈ 9,2, CCT du ciel ≈ 10 500 K.

## Lancer en local

Le navigateur ne charge pas de fichier `.hdr` depuis `file://`, il faut donc un petit serveur :

```bash
python -m http.server 8000
# puis ouvrir http://localhost:8000
```

## Déploiement

Le workflow `.github/workflows/pages.yml` publie le site sur **GitHub Pages** à chaque push sur `main`. Pour l'activer : *Settings → Pages → Source : GitHub Actions*.

## Structure

```
index.html                 application (HTML + JS, sans build)
assets/qwantani_mid_morning_1k.hdr
.github/workflows/pages.yml
docs/screenshot.png
```

## Licence

Code sous licence MIT. HDRI sous licence CC0 (Poly Haven).
