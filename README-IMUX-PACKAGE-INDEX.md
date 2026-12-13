# IMUX package repository index

This archive is laid out for the root of `https://github.com/imux64/ux-main.git`.
Each package directory contains a `pkgfile` at `<package-name>/pkgfile`.

## Verified contents

- Unique package directories: **12,346**
- Native Pakger recipes: **269**
- Metadata-only records: **12,077**
- Duplicate package directory names after merge: **0**

Native recipes from the latest Pakger native-only bundle take precedence over
same-named metadata records from the 12,260-entry index.

**Important:** Metadata-only `pkgfile` files are discovery placeholders. They are
not buildable/installable recipes. They explicitly contain `catalog_only=1`,
empty source/dependency arrays, and no build/install functions. Do not treat
them as native packages until they have been replaced with genuine source-build
recipes.

## Add to the IMUX main repository

Extract these package directories into the root of your cloned `ux-main` repo,
then run:

```sh
git add .
git commit -m "Add Pakger package index"
git push origin main
```

## Counts

The original index contained 12,260 directories. The latest native set
contains 269 real recipes. The merged repository contains
12,346 unique package names.
