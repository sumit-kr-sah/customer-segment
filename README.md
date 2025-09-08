## Git Setup & Workflow

Clone the repository:
```bash
git clone https://github.com/SubisYupp/Customer-Segmentation.git
cd Customer-Segmentation-main
```

Add the original upstream (if you forked):
```bash
git remote add upstream https://github.com/SubisYupp/Customer-Segmentation.git
git remote -v
```

Keep your main branch updated:
```bash
git checkout main
git pull upstream main
git push origin main
```

Create a feature branch:
```bash
git checkout -b feature/short-description
```

Stage & commit changes:
```bash
git add .
git commit -m "feat: add <short description>"
```

Push branch:
```bash
git push -u origin feature/short-description
```

Rebase (before opening PR):
```bash
git checkout main
git pull upstream main
git checkout feature/short-description
git rebase main
```

Resolve merge conflicts (if any), then:
```bash
git add <file>
git rebase --continue
```

Open a Pull Request on GitHub. After merge, clean up:
```bash
git checkout main
git pull upstream main
git branch -d feature/short-description
git push origin --delete feature/short-description
```

Tag a release (optional):
```bash
git tag -a v1.0.0 -m "First stable release"
git push origin v1.0.0
```

## Dataset 📔

[Kaggle link: Customer Personality Analysis Data](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis)
