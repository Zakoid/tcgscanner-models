# TCGScanner — modèles

Fichiers téléchargés par TCGScanner au premier lancement. Ils sont publiés dans les [releases](../../releases) de ce dépôt, avec leur empreinte SHA-256. Le code de l'application est dans un dépôt séparé.

## Release `v4`

| Fichier | Rôle | SHA-256 | Licence |
| --- | --- | --- | --- |
| `best.onnx` | Détection des cartes et des quatre coins, YOLOv8n-Pose (Ultralytics) réentraîné en 640 × 640 sur un jeu synthétique multi-cartes (photos, classeurs, gros plans vidéo), sortie `[1, 17, 8400]`, 12 666 529 octets | `ed35fabfc73c6342b3092f5bf31564bb976d9eadd0f0fdc5d5fa203dfe9e7634` | AGPL-3.0 |

Les autres fichiers restent ceux de `v3` (`dinov2.onnx`) et de `v1`.

## Release `v3`

| Fichier | Rôle | SHA-256 | Licence |
| --- | --- | --- | --- |
| `dinov2.onnx` | Vecteurs visuels `r2` : DINOv2 Base (Meta) affiné pour l'identification des cartes sur photo, quatre jeux (Pokémon, Magic, Yu-Gi-Oh!, One Piece), une classe par illustration (ArcFace), 768 valeurs, entrée 224 × 308, poids fp16, 175 760 359 octets | `e61f42347b42e12971ca894f1ac3476b64ff8dcf3a113de80e748833caf721b8` | Apache-2.0 |

Les autres fichiers restent ceux de `v1`. Les vecteurs de `r2` ne sont comparables ni à ceux de `r1` ni à ceux du DINOv2 d'origine : un catalogue calculé avec un autre modèle est refusé et recalculé.

## Release `v2`

| Fichier | Rôle | SHA-256 | Licence |
| --- | --- | --- | --- |
| `dinov2.onnx` | Vecteurs visuels `r1` : DINOv2 Base (Meta) affiné pour l'identification des cartes sur photo (ArcFace, augmentations synthétiques), 768 valeurs, entrée 224 × 308, poids fp16 | `696ce7b8845d846f40cde462e87857b3dda6d9fed5ad91b7cbf7dc890eda1bf2` | Apache-2.0 |

Les autres fichiers restent ceux de `v1`. Les vecteurs de `r1` ne sont pas comparables à ceux du DINOv2 d'origine : un catalogue calculé avec l'un est refusé par l'autre.

## Release `v1`

| Fichier | Rôle | SHA-256 | Licence |
| --- | --- | --- | --- |
| `dinov2.onnx` | Vecteurs visuels (DINOv2, Meta) | `87c29ffe2530f7178896569f1f16c1c43037c78bda553ba8eb64d17b38b3ce29` | Apache-2.0 |
| `best.onnx` | Détection des cartes et des quatre coins, entraîné à partir de YOLOv8n-Pose (Ultralytics) | `14d3f8f181e7358a86997039b6535f380c58b941a686dab8a4b5196c8c97dba0` | AGPL-3.0 |
| `onnxruntime.dll` | ONNX Runtime 1.24 avec DirectML (Microsoft) | `3345de4dc2bb7a71ed615e711db3bb47b532b1e1e3ca9b3aae4eb6e02e286dd2` | MIT |
| `onnxruntime_providers_shared.dll` | ONNX Runtime (Microsoft) | `0c97b41d3c76f5ccc00c79d7afc4a2bd654544f78ce8bc1d6739ff71059e5843` | MIT |
| `DirectML.dll` | DirectML (Microsoft) | `9f7d19ab3bec5488bbcd572942c202c8ad2cd23d4f6ecf00000a2200e574b6c9` | Licence de redistribution DirectML |

Les modèles OCR PP-OCRv5 (Apache-2.0) sont téléchargés depuis la distribution RapidOCR sur ModelScope et ne sont pas republiés ici.

## Licence de `best.onnx`

`best.onnx` est dérivé des poids YOLOv8n-Pose d'Ultralytics, distribués sous [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html). Il est redistribué sous la même licence. Les autres fichiers gardent la licence de leur éditeur.
