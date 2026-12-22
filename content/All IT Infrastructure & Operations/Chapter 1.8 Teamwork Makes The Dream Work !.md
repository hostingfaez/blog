
1. Tarik latest and bersihkan branch yang dah kena buang 


```bash
git fetch origin --prune
```

2. Tengok semua branch and commits 

```bash
git log --oneline --graph --decorate --all -n 15
```

3. Samakan semua code dari main ke semua branch (contoh)

```bash
git fetch origin --prune

for b in feat/sustainability-eudr-markets feat/sustainability-metrics \
         feat/sustainability-weather feat/weather-real-data \
         fix/weather-water-balance sustainability; do
  git switch "$b"
  git merge main -m "Merge main into $b"
  git push origin "$b"
done
git switch main
```