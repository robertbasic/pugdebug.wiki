Notes for developers/maintainers of pugdebug.

# Syncing gh-pages

```
git checkout gh-pages
git checkout master README.md
mv README.md index.md
```

And add
```
---
layout: index
---
```

To the beginning of `index.md`.

Finally:

```
git add index.md
git commit -m 'Sync master and gh-pages'
git push origin gh-pages
```