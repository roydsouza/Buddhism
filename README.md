# Buddhism

Notes on the Dhamma: the Buddhist worldview and the teachers of the insight and Zen lineages. A public selection of a private notebook; the canon is on the companion [Tipiṭaka](https://roydsouza.github.io/Tipitaka/) site.

**Read it at https://roydsouza.github.io/Buddhism/**

## How it's built

Built with [Quartz](https://quartz.jzhao.xyz/) from a private Obsidian vault. `scripts/export_vault.py` publishes only the pages with no personal notes (decided afresh on each export), leaves out the working files and older untriaged notes, turns links to unpublished pages into plain text, and refuses to publish if a private reference is left. GitHub Actions deploys on every push to `main`.

```sh
python3 scripts/export_vault.py   # vault -> content/
npx quartz build --serve          # preview at http://localhost:8080
```

Site software: Quartz (MIT, `LICENSE.txt`).
