# nedopsano.cz

Básně. Úvodní stránka je obsah, každá báseň má vlastní stránku.

## Nová báseň

Nový soubor `content/RRRR-MM-DD-slug.md`:

```
Title: Název básně
Slug: nazev-basne
Date: 2026-09-15

první řádek
druhý řádek

druhá strofa
```

Jeden konec řádku = zlom řádku (`nl2br`), prázdný řádek = nová strofa.
Mezery na začátku řádku zůstanou (odsazený verš).
Básně se řadí od nejnovější. Každá má vlastní stránku `nedopsano.cz/slug/`.

## Build

```
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
./build.sh html
./build.sh serve     # http://localhost:8000
./build.sh regenerate
```

Publikuje se samo přes `.github/workflows/publish.yml` při pushi do `main`.
