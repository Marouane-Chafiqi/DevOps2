# Lab 2 Git : Workflow Git Collaboratif — De la branche au Pull Request

Dépôt : `https://github.com/lahsainiyassine/lab2-git`

Simulation complète d'un workflow collaboratif à deux développeurs : branches `feature/salutation` et `feature/compteur`, `git fetch origin`, résolution de conflit dans `app.js`, exécution Node.js et fusion de Pull Requests sur `main`.

## Commandes principales

```bash
git checkout -b feature/salutation
git fetch origin && git merge main
node app.js
git log --oneline --graph --all
```

## Captures d'écran d'exécution

<img width="983" height="399" alt="04-historique-graph-final" src="https://github.com/user-attachments/assets/b048eab0-47eb-4e75-95a0-ddd2ca3df6a9" />
<img width="983" height="399" alt="03-resolution-et-execution-node" src="https://github.com/user-attachments/assets/8330bba2-b1ed-46c3-819b-70f5cc47b3dd" />
<img width="983" height="399" alt="02-conflit-merge-appjs" src="https://github.com/user-attachments/assets/de23b1e8-f259-4eef-a0fa-b0e97fce0f08" />
<img width="983" height="399" alt="01-branches-et-git-fetch" src="https://github.com/user-attachments/assets/e9a2e9a7-c120-4e2d-a45b-8025c1d30605" />

