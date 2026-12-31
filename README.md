# MLOps Playground

A browser-based simulator that teaches how Git, DVC and MLflow work together in a machine learning project.

| Tool | What it tracks |
|---|---|
| Git | Code and small DVC pointer files |
| DVC | Datasets |
| MLflow | Experiment settings and results |

## Features

- One terminal for all three tools
- Project folder view showing what is staged, committed or ignored
- DVC cache and remote view
- Table of experiment runs with the best accuracy highlighted
- 8 practice tasks, each with a solution switch

## Commands covered

- **Git:** `init`, `status`, `add`, `commit`, `log`, `checkout`, `rm --cached`
- **DVC:** `init`, `add`, `status`, `remote add`, `push`, `pull`, `checkout`
- **MLflow:** `mlflow ui`, `mlflow runs list`, and logged runs through `python train.py`

## Run it

Open `index.html` in a browser. There is nothing to install.

## Try this first

```bash
git init
dvc init
dvc add data.csv
git add .
git commit -m "Data v1"
python train.py --lr 0.1 --epochs 10
```

## Limitations

This is a teaching simulation. Training and accuracy are made up, the MLflow UI appears as a simple table, and no files are uploaded anywhere. The DVC exercises version the dataset only, not the model file. Progress is lost when the page is reloaded.
