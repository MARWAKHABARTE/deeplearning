# Projet Deep Learning — Version 2 (datasets differents)

Memes etapes et meme structure que la version 1, mais avec d'autres datasets.
Implementation **PyTorch**, execution sur **GPU Apple Silicon (MPS)**.

## Contenu

| Partie | Notebook | Dataset | Tache | Resultat principal |
|--------|----------|---------|-------|--------------------|
| I — MLP | `notebooks/01_mlp_pipeline.ipynb` | Bank Marketing (UCI) | Classif. binaire tabulaire | **90,6 %** accuracy (test) |
| II — CNN | `notebooks/02_cnn_vision.ipynb` | KMNIST | Classif. d'images (gris) | **96,1 %** vs MLP 92,2 % |
| III — RNN/Seq2Seq | `notebooks/03_rnn_seq2seq.ipynb` | Nietzsche + addition | Modele de langage + traduction | GRU **PPL 4,70** ; beam **66,7 %** |

## Rapport
- `Rapport_Deep_Learning_v2.docx` et `Rapport_Deep_Learning_v2.pdf` — rapport detaille
  (table des matieres cliquable + table des figures, chaque bloc et chaque output reel).

## Reproduction
```bash
cd notebooks
jupyter nbconvert --to notebook --execute --inplace 01_mlp_pipeline.ipynb
python build_report.py     # -> ../Rapport_Deep_Learning_v2.docx
```
Datasets telecharges automatiquement (Bank Marketing, Nietzsche) ou via torchvision (KMNIST).
