# Prétraitement (P4 : Jaurès)

Chargement, normalisation et augmentation des images (11 classes).

## Installation
    pip install tensorflow opencv-python numpy matplotlib

## Données attendues
Les images ne sont pas sur GitHub (voir le Drive).

    dataset/
      train/<geste>/   (ou entrainement/)
      val/<geste>/     (ou validation/)
      test/<geste>/

## Utilisation
Test :

    python pretraitement.py chemin/vers/dataset

Entraînement :

```python
from pretraitement import charger_donnees
train, val, test = charger_donnees("chemin/vers/dataset")
```

Application webcam :

```python
from pretraitement import pretraiter_image
entree = pretraiter_image(image_opencv)
```

## Fiche de prétraitement
- Recadrage carré au centre, 128x128, RGB
- Normalisation : division par 255 (ne pas la refaire dans le modèle)
- Augmentation (entraînement seulement) : rotation ±14°, décalage ±10 %, zoom ±15 %, luminosité ±0,2
- Pas de retournement horizontal
- Étiquettes one-hot (`categorical_crossentropy`), classes par ordre alphabétique
- Lots de 32, graine 42
﻿# Dossier de P4 : chargement, normalisation et augmentation

Responsable : [nom]

