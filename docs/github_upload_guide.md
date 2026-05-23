# GitHub Upload Guide

## 1. Initialize repository

```bash
git init
git add .
git commit -m "Initial Faster R-CNN backbone comparison"
```

## 2. Connect remote repository

```bash
git branch -M main
git remote add origin https://github.com/<USERNAME>/<REPOSITORY_NAME>.git
git push -u origin main
```

## 3. Do not commit large checkpoints

The `.gitignore` excludes:

```text
*.pt
*.pth
*.ckpt
```

Store large model checkpoints separately.

## 4. Suggested commit messages

```bash
git add README.md docs results notebooks requirements.txt .gitignore
git commit -m "Add Faster R-CNN backbone comparison results"

git add results/figures
git commit -m "Add training curves and metric figures"

git add notebooks/faster_rcnn_backbone_comparison.ipynb
git commit -m "Add cleaned experiment notebook"
```
